Welcome to the three-mesh-ui wiki!

## HTM - To be renamed?
Examples of three-mesh-ui ship with HyperThreeMesh, which provides an html abstraction over three-mesh-ui.

:exclamation_mark: While html being built on three-mesh-ui, HTM created elements, should always have HTM children instead of ThreeMeshUI default element.

### HTM Features
#### Mimics html elements
```javascript
// HTM itself mimics the Document
const title = HyperThreeMesh.createElement('h1', {textContent:"HTM"});

// element created from HTM mimics HTMLElement
title.style.marginLeft = 0.1;
title.classList.add( 'readme__title');
title.setAttribute('data-foo', 'bar');

```

### CSS & Media queries 
HTM allows limited and undocumented use of css, from `<style>` markups or `<link>` sheets.

```html
<style media="three-mesh-ui">
  h1 { background-color: rgba(0,0,0,0.3); }
</style>
<script>
  
    function init() {
      const title = HyperThreeMesh.createElement( 'h1', { textContent, fontFamily } );
      scene.add( title );

      HyperThreeMesh.loadSheets();

    }

    function loop(){

        ThreeMeshUI.update();
        HyperThreeMesh.update();
    }

</script>
```

Examples tagged with `HTM` are demoing it.

### Live edit & auto detect

When loading sheets from HTM, after defining which media styles should be used ('three-mesh-ui') we can ask to have listeners on sheets.
```javascript
HyperThreeMesh.loadSheets('three-mesh-ui', true);
```
Now HTM will listen changes on any of those stylesheet, or detect new stylesheet being added in order to recalculate styles of any element.

