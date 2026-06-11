# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/gen-hyprel.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/gen-hyprel.c`
- Purpose: host-side build utility that scans relocatable hyp ELF objects and emits linker-assembled relocation metadata used later to rewrite kernel VAs into hyp VAs.
- Important symbols/config: global `elf` holds mapped ELF state; `init_elf()` validates ELF64/AArch64/endianness/`ET_REL`; `emit_rela_abs64()` emits `.word` plus `.reloc ... R_AARCH64_PREL32`; only hyp sections (`.hyp*`) are processed via `emit_rela_section()`.
- Dependencies/integration: depends on ELF layout, `generated/autoconf.h` endianness config, and linker script conventions such as section prefix `.hyp` and symbol prefix `__hyp_section_`. Output becomes an assembly source for `vmlinux` linking.
- Risks/study notes: only a curated relocation allowlist is accepted; unexpected `SHT_REL` or unknown AArch64 relocation types hard-fail the build. Study this together with the hyp linker script and runtime VA fixup consumer.
