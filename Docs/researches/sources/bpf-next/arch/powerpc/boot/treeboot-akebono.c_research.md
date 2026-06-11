# Research: sources/bpf-next/arch/powerpc/boot/treeboot-akebono.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/treeboot-akebono.c`
Purpose: PIBS/treeboot path for IBM AKEBONO. Key symbols: memory-rank probing via `mfdcrx(DDR3_MR0CF + i)`, `ibm_akebono_fixups()`, `local-mac-addr=` command-line stripping, `fdt_set_boot_cpuid_phys()`. Dependencies: DCR helpers, `libfdt`, 44x reset helper, local `strtoull`, serial/FDT init. Role: derives RAM size from DDR controller registers, extracts an optional MAC from PIBS userdata, fixes memory and SD controller behavior, and sets boot CPU ID in the DT. Risks/study: command-line surgery is manual, register constants are hardware-specific, and MAC is only applied if `/plb/opb/ethernet` exists.
