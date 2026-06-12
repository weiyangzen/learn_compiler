# Research: sources/autoconf/build-aux/gendocs.sh

## Purpose

`gendocs.sh` generates a GNU manual in multiple output formats from a Texinfo source, then builds a web-ready output directory containing compressed artifacts and an `index.html`. In the Autoconf tree it is part of the distributed maintainer toolchain rather than the ordinary end-user build path.

## Important APIs/Data Structures

Key configuration variables are `MAKEINFO`, `TEXI2DVI`, `DOCBOOK2HTML`, `DOCBOOK2PDF`, `DOCBOOK2TXT`, `TEXI2HTML`, `GENDOCS_TEMPLATE_DIR`, `PACKAGE`, `MANUAL_TITLE`, `EMAIL`, `htmlarg`, `infoarg`, `texarg`, `split`, and booleans such as `generate_ascii`, `generate_html`, `generate_info`, and `generate_tex`. The main helper functions are `calcsize`, `copy_images`, and `html_split`. The `gendocs_template` file acts as an external template data structure for the generated index page.

## Control Flow

The script parses options controlling input source, output directory, include paths, enabled formats, HTML splitting strategy, DocBook conversion, and tool overrides. It resolves the Texinfo source file by explicit `-s` or by probing `PACKAGE.texinfo`, `.texi`, or `.txi`, then verifies that `gendocs_template` is readable. It creates the output directory, then conditionally generates Info, DVI, PDF, ASCII, and HTML artifacts, compressing several outputs and recording approximate sizes. The HTML path either uses `makeinfo` or `texi2html`; in both cases it can produce monolithic HTML plus split HTML tarballs and directory trees, while `copy_images` scans generated HTML to copy referenced images. It then creates a source tarball, optionally re-runs the pipeline through DocBook formats, and finally instantiates `index.html` by substituting measured sizes and package metadata into the template.

## Dependencies

The script depends on shell utilities, `makeinfo`, `texi2dvi`, `gzip`, `tar`, `sed`, Perl, and optionally `texi2html` and DocBook tools. It also relies on a local `gendocs_template` file and on Texinfo include directories passed through `-I`. Some logic branches on the version of `makeinfo` to decide whether `--trace-includes` is available.

## Integration Points

`gendocs.sh` is distributed via `Makefile.am` and is refreshed by `fetch.pl` from gnulib. It integrates with project documentation directories by consuming Texinfo sources and producing web artifacts for GNU websites. The script’s outputs and template contract match GNU maintainer documentation workflows rather than the normal package install process.

## Risks

The script assumes a relatively traditional Texinfo toolchain and a writable working directory. Output correctness depends on external tool behavior, including subtle differences between `makeinfo` and `texi2html`. Image handling for HTML is intentionally heuristic and only scans generated HTML for `<img src=...>` references. The use of `eval` when building command strings means quoting mistakes in option values or environment overrides can cause failures. The source-tarball generation path also changes behavior across `makeinfo` versions.

## Test/Build Signals

Success is visible through populated output directories containing expected `.info.tar.gz`, `.pdf`, `.dvi.gz`, `.txt`, `.html`, split HTML tarballs, `*.texi.tar.gz`, and `index.html` files. The script prints each generated command, which helps isolate toolchain failures. Missing template files, missing source manuals, or absent DocBook tools produce immediate errors. Size placeholders in the final `index.html` are also a signal that each generation stage ran to completion.
