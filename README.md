# Tạo venv (nếu muốn)
python -m venv venv
venv\Scripts\activate   # Windows
# source venv/bin/activate  # Linux/Mac

# Cài thư viện
pip install -r requirements.txt 
<!-- split database -->
python src/split_dataset.py --raw_dir ./data_raw --out_dir ./data --train_ratio 0.8

<!-- train mô hình -->
python src/train.py --data_dir ./data --epochs 30 --batch_size 32 --num_workers 4 --patience 5
python src/train.py --out_dir ./outputs --resume_from non
python src/train.py --out_dir ./outputs

<!-- script evaluate -->
python src/evaluate.py --data_dir ./data --checkpoint outputs/checkpoints/best_model.pth
python src/evaluate.py
<!-- chạy flask api -->
python flask_api.py
<!-- resume trainning -->
python src/train.py --data_dir ./data --epochs 30 --resume outputs/checkpoints/best_model.pth
<!-- xem các tiến trình: ảnh  -->
  venv\Scripts\tensorboard.exe --logdir outputs\logs --bind_all