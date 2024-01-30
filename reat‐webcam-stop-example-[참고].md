class WebcamCapture extends React.Component {
  setRef = (webcam) => {
    this.webcam = webcam;
  }

  stop = () => {
    let stream = this.webcam.video.srcObject;
    const tracks = stream.getTracks();
    
    tracks.forEach(track => track.stop());
    this.webcam.video.srcObject = null;
  };

  render() {
    return (
      <div>
        <Webcam
          audio={false}
          ref={this.setRef}
        />
        <br />
        <button 
          onClick={this.stop}
        >Stop</button>
      </div>
    );
  }
}

ReactDOM.render(
  <WebcamCapture />,
  document.getElementById('root')
);

[참고 링크](https://codepen.io/mozmorris/pen/PBezdq)
[Webcam 속성 설명](https://github.com/mozmorris/react-webcam) 