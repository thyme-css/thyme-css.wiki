# How will thyme be installed and used?

**Install**

```bash
yarn add thyme-css
```

**React Use**

```css
/* styles.css */
@import "thyme-css";
```

```jsx
/* AnyComponent.js */
import "./styles.css";

export default () => {
  return <div className="flex flex-column md:flex-reverse-column" />
}

```