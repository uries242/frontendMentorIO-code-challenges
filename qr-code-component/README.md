# Frontend Mentor - QR code component solution

# Overview - Frontend Mentor is a UK-based online learning platform founded in 2018 by Matt Studdert to help aspiring Web Developers improve their front-end coding skills by building real projects. 


This is my solution to the QR code component challenge provided by Frontend Mentor (https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 


### Links
- Solution: https://github.com/uries242/qr-code-component 


### Built with
- Semantic HTML5 markup
- CSS custom style guide
- Flexbox
- Mobile-first workflow


### What I learned
Completing this exercise reminded me how CSS 'fails silently' and that border-radius must be applied directly to the element with a visible background. I also learned more about CSS unit selection and the role they play in reponsive design. 


```html
<body>
  <main>

    <div class="background">

      <div class="qr-code">
        <img src="./images/image-qr-code.png" alt="QR code image">
      </div>

      <div class="subtitle">
        <h2>Improve your front-end skills by building projects</h2>
        <p>Scan the QR code to visit Frontend Mentor and take your coding skills to the next level</p>
      </div>

    </div>

  </main>
</body>```

```css
body {
  width: 100%;
  height: 100vh;
  margin: 0;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: hsl(212, 45%, 89%);
  font-family: "Outfit", sans-serif;
  justify-content: center;
}


### Continued development
This was 1 of 3 challenges provided by Frontend Mentor. I plan continue with the other challenges to reinforce my Frontend learning.


### Useful resources
https://youtu.be/1Rs2ND1ryYc?si=o0GTs5-D6O3fvz8U - This is a great resource for beginner Web Devs. The instructor presents the information in a very clear and easy to follow manner.   

https://youtu.be/2IV08sP9m3U?si=c5S4zBDIPnHeZN0o - This is also a great quick resource on Responsive Web Design.  

The following pages from w3schools was also visited:
https://www.w3schools.com/css/css3_flexbox_container.asp
https://www.w3schools.com/css/css3_flexbox_container_justify.asp
https://www.w3schools.com/css/css3_flexbox_container_align.asp
https://www.w3schools.com/css/css_units.asp

### AI Collaboration
AI chatbot ChatGPT was used as a last resource to clarify and rephrase verbose technical jargon in the MDS Reference. It provided me with a simplified explanation regarding CSS Flexbox and alignment that significantly aided me in the debugging process.  

## Acknowledgments
Special thanks to Jazma and Billy for sharing their code, insight and constructive feedback.

