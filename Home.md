Welcome to the EasyCamera2 wiki!

关于前置摄像头镜像翻转问题，拍照已经解决，拍摄视频GPUImage模式也解决了，拍摄视频常规模式需要自行处理，推荐解决方案：

implementation 'com.github.yangjie10930:EpMedia:v1.0.1'

```java
@Override
public void onComplete(Uri uri, String inputPath, Bitmap thumbnail) {
    String outputPath = inputPath + "-1.mp4";
    EpVideo epVideo = new EpVideo(inputPath);
    // 水平镜像翻转
    epVideo.rotation(0, true);
    EpEditor.exec(epVideo, new EpEditor.OutputOption(outputPath), new OnEditorListener() {
        @Override
        public void onSuccess() {
            Log.e(TAG, "EpEditor onSuccess");
        }

        @Override
        public void onFailure() {
            Log.e(TAG, "EpEditor onFailure");
        }

        @Override
        public void onProgress(float progress) {
            Log.e(TAG, "EpEditor onProgress " + progress);
        }
    });
}
```