# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/Makefile

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/Makefile`
- Purpose: build rules for the `ixgbevf` virtual-function driver module.
- Important symbols/configuration: `obj-$(CONFIG_IXGBEVF) += ixgbevf.o`; base objects are `vf.o mbx.o ethtool.o ixgbevf_main.o`; `ipsec.o` is compiled only with `CONFIG_IXGBEVF_IPSEC`.
- Dependencies: driven by Kconfig symbols `CONFIG_IXGBEVF` and `CONFIG_IXGBEVF_IPSEC`.
- Integration role: defines the translation-unit composition of the VF module and makes IPsec offload an optional feature slice.
- Risks: feature skew is possible if headers assume IPsec support without respecting the config guards, but the visible code uses `#ifdef CONFIG_IXGBEVF_IPSEC` in `ixgbevf.h`.
- Study notes: this file is the quickest map of which sources are core versus optional.
