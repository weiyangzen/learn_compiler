# Research: sources/dtc/meson_options.txt

## Purpose
This file declares the Meson options that parameterize the DTC build: tool enablement, assumption mask, optional dependency features, tests, and wheel-only packaging mode.

## Important APIs/Data Structures
- Boolean options: `tools`, `tests`, and `wheel-only`.
- Integer option: `assume-mask`.
- Feature options: `yaml`, `valgrind`, and `python`.

## Control Flow
There is no runtime control flow, but the option values directly gate branches in `sources/dtc/meson.build` and `sources/dtc/libfdt/meson.build`.

## Dependencies
These declarations depend on Meson's option system and are consumed by the build scripts in this subset.

## Integration Points
`assume-mask` feeds the `-DFDT_ASSUME_MASK=` compiler define, changing `libfdt` safety behavior. `wheel-only` changes install behavior for both the library and Python bindings. The feature options affect dependency discovery and target inclusion.

## Risks
`assume-mask` is the highest-risk knob because it can intentionally remove safety checks. `wheel-only` also changes install semantics enough that packaging and normal distro/library builds can diverge.

## Test/Build Signals
The option file itself is validated by Meson parsing. The real signal comes from building with different option combinations and verifying the expected targets appear or disappear.
