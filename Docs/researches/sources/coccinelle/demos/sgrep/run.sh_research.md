# Research: sources/coccinelle/demos/sgrep/run.sh

## Purpose
A batch script for running `spatch.opt` in `-sgrep` mode over a Linux tree and collecting result markers. It automates both semantic grep execution and post-processing with an external `doit` helper.

## Important APIs/Data Structures
- Operational commands referenced in the script/text include `spatch`, `spatch.opt`, `find`, `grep`, `tr`.

## Control Flow
The script first runs `find ... -exec ../../spatch.opt ... -sgrep -save_output_file`, then scans generated `*.cocci_res` files and pipes marked results into `err_found`.

## Dependencies
- It expects a `linux` subtree, `../../spatch.opt`, an `intr4.cocci` rule, and a `doit` helper script in the current directory.
- External command dependencies include `spatch`, `spatch.opt`, `find`, `grep`, `tr`.

## Integration Points
The file integrates with semantic-grep demos under `sources/coccinelle/demos/sgrep`, where `spatch` is used in search mode rather than full transformation mode.

## Risks
The script uses relative paths and ambient filesystem layout assumptions, so it is easy to break outside the expected demo tree.

## Test/Build Signals
The direct signal is successful shell execution in the expected demo directory with the referenced helper binaries and rule files present.
