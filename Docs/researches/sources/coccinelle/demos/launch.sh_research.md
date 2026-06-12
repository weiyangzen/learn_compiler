# Research: sources/coccinelle/demos/launch.sh

## Purpose
A convenience launcher that runs `spatch` over every `*.c` file in the current demos directory with standardized quieting flags. It is the batch driver for the local demo corpus.

## Important APIs/Data Structures
- Operational commands referenced in the script/text include `spatch`, `tr`.

## Control Flow
The script defines a shared `ARGS` string, loops over `*.c`, and invokes `../spatch` with the matching `${i}occi` rule file and shared ISO file. The loop is linear and depends on filename conventions.

## Dependencies
- It assumes `../spatch`, `../standard.iso`, and per-source `.cocci` companions exist relative to the demos directory.
- External command dependencies include `spatch`, `tr`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
The script uses relative paths and ambient filesystem layout assumptions, so it is easy to break outside the expected demo tree.

## Test/Build Signals
The direct signal is successful shell execution in the expected demo directory with the referenced helper binaries and rule files present.
