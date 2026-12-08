# Zhenyuan Wang

I am a cosmologist at Caltech/IPAC working on field-level inference, large-scale structure, and cosmological inference. This repository hosts my [academic homepage](https://zywang-cosmo.github.io/).

## Editing the site

| To update | Edit |
| --- | --- |
| Biography and portrait | [index.html](index.html) and [assets/profile.jpg](assets/profile.jpg) |
| Research directions | [research.html](research.html) |
| Publication list and individual paper summaries | [publications.html](publications.html) and [summaries/](summaries/) |
| Public code and data, including CompressedSNeLogrp | [code-data.html](code-data.html) |
| Talks | [talks.html](talks.html) |
| CV preview and download | Replace [assets/Zhenyuan_Wang_CV.pdf](assets/Zhenyuan_Wang_CV.pdf) to update both. Edit [cv.html](cv.html) for layout changes. |
| Typography and layout | [style.css](style.css) for the site and [publications.css](publications.css) for publications and summaries |

### Adding a paper

1. Add the paper at the top of the continuous list in `publications.html`. Include the authors, citation, arXiv link, and DOI if available. Mark the name **Zhenyuan Wang** with `<strong>`.
2. Copy an existing summary into `summaries/<arXiv-ID>.html`. Update the title, authors, source links, and related research direction. Write a short account of the question and main result using the public paper.
3. Link the **Summary** button to the new file. Match the return link to the list entry’s ID. For example, [the summary for arXiv 2605.19188](summaries/2605.19188.html) returns to [its publication entry](publications.html#paper-2605-19188).

## Preview and publish

From the repository root, start a local preview with Python 3:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/) and check the edited page. For a new paper, follow its Summary button and return link. Stop the preview with Ctrl+C.

GitHub Pages serves the static HTML and CSS directly from the root of `main`. To publish, push the reviewed changes to `main` or merge a pull request into it. After the [Pages deployment](https://github.com/zywang-cosmo/zywang-cosmo.github.io/actions/workflows/pages/pages-build-deployment) finishes, check the updated page on the [live site](https://zywang-cosmo.github.io/).
