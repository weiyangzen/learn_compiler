# Research: sources/bpf-next/include/dt-bindings/pinctrl/nomadik.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/nomadik.h`
Purpose: small constant set for Nomadik/Ux500-style pin configuration properties in device tree.

Important symbols/configuration: separate enums describe active input/output state (`INPUT_*`, `OUTPUT_*`, `DIR_OUTPUT`), sleep-mode behavior (`SLPM_*` families), wakeup enable, GPIO mode, and sleep pull-disconnect. Values are compact integers rather than bitmasks, so bindings likely interpret them as field values.

Dependencies/integration role: standalone header with no includes. It serves as shared ABI between DTS files and the Nomadik pinctrl binding/parser.

Risks: several domains reuse the same numeric values with different meanings (`0/1/2` recur across active mode, sleep mode, output levels), so using the wrong constant family would still preprocess successfully but change semantics. There is no namespace beyond macro naming.

Study notes: treat these as per-property enums, not combinable flags unless the binding explicitly says so.
