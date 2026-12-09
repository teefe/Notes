# HTML Fundamentals Answers

**1. What is HTML?**
HTML stands for **HyperText Markup Language**. It's the standard language used to structure content on the web — defining elements like headings, paragraphs, links, images, and more. Browsers read HTML and render it into the pages you see.

**2. Why isn't HTML considered a programming language?**
Because it has no logic. A programming language can make decisions, store and manipulate data, loop, and compute. HTML is a **markup language** — it only *describes structure and meaning* of content. It can't perform calculations, use variables, or execute conditional logic (that's what JavaScript is for).

**3. What is an HTML element?**
An element is a complete building block of an HTML document, typically made of:
- An **opening tag** — e.g. `<p>`
- **Content** — e.g. `Hello`
- A **closing tag** — e.g. `</p>`

Together: `<p>Hello</p>`. Some elements are "void" (self-closing), like `<img>` or `<br>`.

**4. What is an attribute?**
An attribute provides **extra information about an element** and lives inside the opening tag as a name/value pair. Example: in `<a href="https://example.com">`, `href` is the attribute and the URL is its value.

**5. What does `<!DOCTYPE html>` do?**
It tells the browser which **version of HTML** the document uses. `<!DOCTYPE html>` declares **HTML5** and puts the browser into "standards mode," so it renders the page according to modern specifications rather than legacy quirks.

**6. What is the purpose of `<head>`?**
The `<head>` holds **metadata** about the page — information *about* the document rather than content shown to users. It typically contains the `<title>`, character encoding (`<meta charset>`), viewport settings, linked CSS files, scripts, and other meta tags.

**7. What is the purpose of `<body>`?**
The `<body>` contains **all the visible content** of the page — text, images, links, buttons, forms, etc. Everything a user sees and interacts with lives inside `<body>`.

**8. What does `href` do?**
`href` stands for **hypertext reference**. On an `<a>` (anchor) tag it specifies the **destination URL** the link points to — a web page, file, email address (`mailto:`), phone number (`tel:`), or a section of the same page (`#id`).

**9. Why is `alt` important for images?**
The `alt` attribute provides **alternative text** for an image. It matters because:
- **Accessibility** — screen readers read it aloud for visually impaired users.
- **Fallback** — it displays if the image fails to load.
- **SEO** — search engines use it to understand image content.
- It should describe the image's purpose concisely.

**10. What did I learn from DevTools?**
(Since this one is about *your* experience, here's the typical takeaway — tailor it to what you actually did.) DevTools lets you **inspect and experiment with a page's live HTML and CSS**. You can:
- View and edit the DOM in real time (changes are temporary)
- See which CSS rules apply to an element and toggle them
- Check the box model (margin, border, padding, content)
- Debug JavaScript in the Console
- Inspect network requests, performance, and accessibility

The big lesson: you can **learn by dissecting real sites** and see immediately how markup and styles produce what's on screen.