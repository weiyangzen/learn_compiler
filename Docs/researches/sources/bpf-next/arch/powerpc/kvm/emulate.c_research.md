# Research: sources/bpf-next/arch/powerpc/kvm/emulate.c

Source group: `group-000832-22cbe89061ed`
Grouped report: `Docs/researches/groups/group-000832-22cbe89061ed_research.md`

## `sources/bpf-next/arch/powerpc/kvm/emulate.c`
- Purpose: generic PowerPC KVM instruction emulation for traps, `mfspr`, `mtspr`, decrementer behavior, and fallback dispatch to subarchitecture-specific emulators.
- Important symbols/config: `kvmppc_emulate_dec()` arms the host hrtimer for DEC; `kvmppc_emulate_instruction()` fetches the last instruction, decodes op/xop, handles generic cases, then calls `vcpu->kvm->arch.kvm_ops->emulate_op`. `CONFIG_PPC_BOOK3S` and `CONFIG_BOOKE` alter exception injection behavior.
- Dependencies: relies on generic register helpers, instruction decode macros from `asm/disassemble.h`, and backend `kvmppc_ops`.
- Integration role: top-level synchronous instruction trap handler shared across PowerPC KVM modes.
- Risks: instruction length handling is still fixed to 4 bytes in the final PC advance comment, so prefixed-instruction support would require care. Unsupported emulation paths can fall through to repeated guest faults if exception injection is wrong.
- Study notes: distinguish generic `mfspr`/`mtspr` coverage here from backend-specific SPR coverage in files like `e500_emulate.c`.
