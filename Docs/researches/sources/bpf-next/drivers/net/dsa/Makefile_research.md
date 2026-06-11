# Research: sources/bpf-next/drivers/net/dsa/Makefile

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/Makefile`
- Purpose: build map for DSA drivers and subdirectories.
- Important symbols: each `obj-$(CONFIG_...)` line ties Kconfig symbols to concrete objects, including composite objects like `bcm-sf2-objs := bcm_sf2.o bcm_sf2_cfp.o`.
- Dependencies/integration: `obj-y += b53/` and other subdirs mean the vendor subtree Makefiles decide which transport/common pieces build once the directory is entered. The file mirrors the top-level DSA Kconfig structure.
- Risks/study notes: watch the split between common core objects and transport wrappers; for B53, `b53_common.o` is built by `CONFIG_B53`, while MDIO/SPI/MMAP/SRAB backends are separate symbols.
