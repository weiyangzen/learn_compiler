# Research: sources/bpf-next/include/linux/mfd/mt6359p/registers.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6359p/registers.h`
Purpose: MT6359P variant-specific register and field definitions. This is not a generic MT6359 header; it captures address deltas and extra controls for the `P` variant.

Important symbols/configuration: `MT6359P_CHIP_VER` identifies the variant. The file defines selected raw register offsets, then a large alias layer similar to MT6359’s regulator field mapping. `MT6359P_TOP_TRAP`, `MT6359P_TOP_TMA_KEY`, `MT6359P_VM_MODE_ADDR`, `MT6359P_TMA_KEY_ADDR`, and `TMA_KEY` indicate an unlock or privileged-write mechanism. Several regulator ELR/monitor addresses differ from MT6359, and there is explicit support for a GPU11 SSHUB path and VEMC ELR programming.

Dependencies: intended for variant-aware PMIC/regulator code after chip identification.

Integration role: allows shared driver logic to target MT6359P-specific register placements without open-coded address differences.

Risks: the file duplicates many concepts from MT6359 with shifted offsets, so wrong-header use would silently program the wrong registers. Some macros only provide address aliases without explicit masks/shifts, so callers must know when defaults from sibling logic still apply. The unlock/key path is safety-critical if writes are gated by trap state.

Study notes: many register names mirror MT6359 exactly but at different addresses, which makes side-by-side diffing the best way to understand what changed. The explicit chip version constant is the entry point for that branching.
