# Research: sources/bpf-next/arch/riscv/include/asm/runtime-const.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/runtime-const.h`
Runtime constant patching infrastructure using self-described placeholder instructions and text patching. Important pieces are `runtime_const_ptr`, `runtime_const_shift_right_32`, `runtime_const_init`, and low-level fixups `__runtime_fixup_32`, `__runtime_fixup_ptr`, `__runtime_fixup_shift`; 64-bit paths use alternatives for ZBA/ZBKB-optimized constant assembly. It depends on alternative/text-patching/cacheflush machinery and is forbidden for modules. Risk/study point: this is live text rewriting with explicit icache maintenance and endianness-aware instruction parcel updates.
