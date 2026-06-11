# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-wrappers.S

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-wrappers.S`
- Purpose: provides the assembly wrapper `__opal_call` that transitions from Linux into OPAL firmware and restores machine state on return.
- Important symbols/config: `__opal_call`, stack parameters `STK_PARAM(R11)` for opcode and `STK_PARAM(R12)` for saved MSR, `opal_return`, HSRR0/HSRR1 programming, endian-specific MSR restore path.
- Dependencies: PowerPC low-level ABI, hypervisor return (`hrfid`), TOC loading, symbols `opal` and `opal_return`.
- Integration role: this is the binary boundary for OPAL ABI calls used by higher-level C wrappers; it loads the firmware entry/TOC pair and returns with the proper endianness/Toc restored.
- Risks: endian restore is architecture-sensitive and uses raw opcodes in LE builds; any stack-layout mismatch with C glue would break the firmware ABI.
- Study notes: comments document the register contract; OPAL return always comes back big-endian and may need explicit MSR restoration.
