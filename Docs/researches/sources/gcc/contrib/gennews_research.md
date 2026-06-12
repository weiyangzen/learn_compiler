# Research: sources/gcc/contrib/gennews

## Purpose
`gennews` generates the GCC `NEWS` file by scraping release-note pages from the GCC website and converting them to plain text. It provides a mechanically reproducible aggregate history of releases from EGCS 1.0 onward.

## Important APIs/data structures
The main data is the `files` multiline shell variable listing release-note pages grouped by release directory, and the `header` separator string used between dumps. There are no shell functions.

## Control flow
After `set -e`, the script prints a fixed preamble explaining scope, then iterates over every path in `files`. For each path it constructs `website + file`, echoes the URL, and invokes `lynx -dump` with `TERM=vt100` so the output remains stable and noninteractive. A separator line is printed after every fetched page.

## Dependencies
Depends on network access to `http://gcc.gnu.org/` and on `lynx` being installed. It also assumes those historic release-note paths still exist.

## Integration points
Its output is suitable for redirecting into the top-level `NEWS` file or into release-documentation generation steps. The release list embeds GCC’s website structure as an implicit contract.

## Risks
This is a scraping script with no schema validation. Any change in site availability, protocol handling, or `lynx` output formatting can alter generated text. Because it uses `http`, transport assumptions are dated.

## Test/build signals
The only signal is successful iteration through all URLs without `lynx` or shell failure. Each echoed URL followed by dumped page text acts as a trace of progress.
