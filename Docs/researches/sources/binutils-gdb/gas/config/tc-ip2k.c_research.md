# Research: sources/binutils-gdb/gas/config/tc-ip2k.c

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-ip2k.c`
- Purpose: CGEN-based GAS backend for Scenix IP2K/IP2xxx, handling instruction assembly, target options, section alignment behavior, and relocation policy.
- Important symbols/configuration: `ip2k_insn` is the per-instruction CGEN work buffer; `force_code_align` tracks whether an executable section switch should force word alignment; `ip2k_mach`/`ip2k_mach_bitmask` are selected by `--mip2022` or `--mip2022ext`.
- Key functions: `md_begin` opens the CGEN CPU descriptor and sets big-endian mode; `md_assemble` assembles one instruction and adds special `BFD_RELOC_IP2K_PC_SKIP` parsing for unconditional skip instructions; `md_cgen_lookup_reloc` maps operands to IP2K relocations; `ip2k_force_relocation` keeps many relocs for the linker; `ip2k_apply_fix` has special FR-field preservation logic; `ip2k_elf_section_flags` marks code sections so later section changes trigger alignment.
- Dependencies: GAS core (`as.h`, `subsegs.h`), CGEN (`cgen.h`, `ip2k-desc.h`, `ip2k-opc.h`), ELF definitions (`elf/common.h`, `elf/ip2k.h`), and standard ELF section helpers like `obj_elf_section`.
- Integration role: binds CGEN instruction descriptions into GAS, customizes text/section pseudo-ops, and ensures section changes into code keep required alignment semantics.
- Risks: relaxation is explicitly unsupported (`md_estimate_size_before_relax` fatals); `md_pcrel_from` aborts if reached; skip relocation setup is special-case logic that depends on parse-time address expression handling; `ip2k_apply_fix` mutates raw encoded operands and is sensitive to operand layout.
- Study notes: the backend is relatively thin because CGEN handles most encode/decode work. The non-CGEN-heavy areas worth studying are section alignment and the forced-relocation/fixup exceptions.
