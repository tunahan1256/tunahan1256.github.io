---
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      show_education: false
      background:
        gradient_mesh:
          enable: false
        image:
          filename: me.png
          filters:
            brightness: 0.5
          size: cover
          position: center
          parallax: false
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        - My research focuses on gene regulatory networks (GRNs), aiming to understand how interactions between genes give rise to complex cellular behavior and cell fate decisions.
        - I employ approaches from statistical physics, dynamical systems theory, and machine learning to infer gene regulatory interactions from single-cell transcriptomic data and investigate the underlying regulatory dynamics.
        - I am particularly interested in the emergence of collective behavior, stability, and attractor states in biological networks.
    design:
      columns: '1'
---
