# Research: sources/automake/lib/gendocs.sh

## Purpose
`gendocs.sh` is a documentation publishing helper from Gnulib that Automake distributes. It converts a Texinfo manual into multiple output formats and assembles a template-driven output directory suitable for GNU project web/manual hosting.

## Important APIs/Data Structures
- User-facing configuration is driven by shell variables such as `MAKEINFO`, `TEXI2DVI`, `DOCBOOK2HTML`, `DOCBOOK2PDF`, `DOCBOOK2TXT`, `TEXI2HTML`, `GENDOCS_TEMPLATE_DIR`, and `EMAIL`.
- Command-line state is stored in booleans like `generate_ascii`, `generate_html`, `generate_info`, `generate_tex`, plus mode flags `use_texi2html`, `docbook`, and `default_htmlarg`.
- Core metadata includes `PACKAGE`, `MANUAL_TITLE`, `srcfile`, `outdir`, `dirs`, `dirargs`, `commonarg`, `htmlarg`, `infoarg`, `texarg`, and `split`.
- The companion template file `gendocs_template` is an implicit API: the script refuses to proceed if it is unreadable.

## Control Flow
- Startup initializes tool defaults and parses options in a `while test $# -gt 0` loop, building up output-mode flags and command arguments.
- Source discovery resolves the manual file either from `-s` or from `PACKAGE.{texinfo,texi,txi}`.
- The script validates the template, creates the output directory, then conditionally runs the enabled generation phases for Info, TeX/DVI/PDF, ASCII, HTML, and optional DocBook conversions.
- Later steps copy assets, write index pages through the template, and optionally bundle source files into an archive for publication.

## Dependencies
- External tools include `makeinfo`, `texi2dvi`, `texi2html`, `perl`, `tar`, `gzip`/`compress`, `mkdir`, `mv`, `ln`, `ls`, `rm`, and `sed`, plus optional `docbook2html`, `docbook2pdf`, and `docbook2txt`.
- It depends on the presence of `gendocs_template` in `GENDOCS_TEMPLATE_DIR`.
- Texinfo and possibly image assets from the manual source tree are required inputs.

## Integration Points
- Distributed through `sources/automake/lib/local.mk`, making it available to projects that ship GNU-style manuals.
- Uses the adjacent `gendocs_template` file as a stable formatting contract.
- Fits maintainer or release workflows rather than normal end-user builds; it is an auxiliary script, not something invoked by core Automake-generated rules.

## Risks
- Output quality depends on many optional toolchains; missing or behaviorally different formatters can change generated manuals substantially.
- The script mixes publication assembly with conversion logic, so template drift or URL defaults can produce broken web output even when conversions succeed.
- Shell quoting around file names and extra source inclusions is careful but still exposed to spaces or odd paths if downstream callers are sloppy.

## Test/Build Signals
- Success is signaled by the existence of populated `manual/` output trees and generated format files for the enabled targets.
- The script has built-in guardrails: it aborts on unreadable templates and, through `#!/bin/sh -e`, stops when generation commands fail.
- Build-system evidence is indirect: distribution of the script via `lib/local.mk` and presence of the template alongside it.
