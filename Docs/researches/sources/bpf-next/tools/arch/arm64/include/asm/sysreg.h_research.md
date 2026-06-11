# Research: sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/asm/sysreg.h`
- Purpose: the main arm64 system-register and system-instruction encoding layer for tools code, covering raw encodings, named sysregs, read/write helpers, barriers, TLBI/AT opcodes, SCTLR/MAIR field constants, and related architectural bitfields.
- Important symbols and deps: `sys_reg()`, `__emit_inst`, `read_sysreg[_s]`, `write_sysreg[_s]`, `sysreg_clear_set[_s]`, `read_sysreg_par()`, many `SYS_*` register encodings, and large feature/bit definitions. It depends on Linux bit helpers, KASAN tag constants, [`asm/gpr-num.h`](sources/bpf-next/tools/arch/arm64/include/asm/gpr-num.h), `asm/alternative.h`, and generated `"asm/sysreg-defs.h"`.
- Integration/risk/study notes: this is a core binary-tooling header; generated and handwritten encodings coexist, so generation consistency matters. Risks are assembler-version compatibility, config-conditioned instruction emission (`CONFIG_BROKEN_GAS_INST`, endianness), and subtle architectural side effects from direct sysreg access macros.
