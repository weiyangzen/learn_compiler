# Research: sources/bpf-next/drivers/net/ethernet/wangxun/Makefile

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/Makefile`
- Purpose: top-level build wiring for Wangxun Ethernet drivers.
- Important symbols: `obj-$(CONFIG_LIBWX) += libwx/`, plus per-driver subdirectories `txgbe/`, `txgbevf/`, `ngbe/`, `ngbevf/`.
- Integration role: confirms the subtree is modularized around a common helper library and separate PF/VF device families.
- Study notes: nothing here implies object sharing between PF/VF beyond `libwx`; the actual driver composition is delegated to subdirectory makefiles.
