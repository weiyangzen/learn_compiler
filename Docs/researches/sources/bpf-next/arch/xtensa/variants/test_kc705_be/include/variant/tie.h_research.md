# Research: sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/variants/test_kc705_be/include/variant/tie.h`
- Purpose: structured save-area metadata for `test_kc705_be`, including AudioEngineLX coprocessor state.
- Important symbols/config: two coprocessors exist logically (`CP1 AudioEngineLX`, `CP7 XTIOP` with zero state); NCP save area is `36` bytes over 9 entries; CP1 save area is `120` bytes over 18 entries; total optional-state area is `160` bytes with `8`-byte alignment.
- Dependencies/integration: paired with the complex CP1 assembler macros and used by ABI/debug/save-area tooling.
- Study note: CP1 register list mixes user regs (`AE_*`) and register-file entries (`aep*`, `aeq*`), making this the most ABI-sensitive TIE description in the subset.
