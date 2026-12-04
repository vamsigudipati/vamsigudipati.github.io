GLightbox, built files, pinned.

glightbox.min.js and glightbox.min.css are the copies bundled with Quarto 1.11.9
(share/formats/html/glightbox/), the same library Quarto's own lightbox uses on the blog.
LICENSE.md is GLightbox's own licence (MIT, Biati Digital), from github.com/biati-digital/glightbox.

sha256
03dfe1fbce92a9f17fcd1a1501213bd820d050ab085c338419ab06a3631c9459  glightbox.min.js
6d3f62d4d17969f9c70e9438cf671004725019e868123f2ebc295a006f8d5d2d  glightbox.min.css
41555b530e2e4e65cc9956cf581f69942fd29fac9400e76b136f504f49e157f4  LICENSE.md

The page builder copies this folder to ~/Content-Writer/assets/vendor/glightbox/ on every build;
every page loads it from there, never from an outside host.
