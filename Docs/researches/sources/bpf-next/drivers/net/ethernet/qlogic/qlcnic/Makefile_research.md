# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/Makefile

Source group: `group-002625-9b5456e0e8a1`
Grouped report: `Docs/researches/groups/group-002625-9b5456e0e8a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/Makefile`

- Purpose: Kbuild composition for the `qlcnic` driver.
- Important configuration:
  - Base module: `obj-$(CONFIG_QLCNIC) := qlcnic.o`
  - Always-built object list for the driver includes generic pieces plus 83xx support: `qlcnic_hw.o`, `qlcnic_main.o`, `qlcnic_init.o`, `qlcnic_ethtool.o`, `qlcnic_ctx.o`, `qlcnic_io.o`, `qlcnic_sysfs.o`, `qlcnic_minidump.o`, `qlcnic_83xx_hw.o`, `qlcnic_83xx_init.o`, `qlcnic_83xx_vnic.o`, `qlcnic_sriov_common.o`.
  - Optional feature objects:
    - `CONFIG_QLCNIC_SRIOV` adds `qlcnic_sriov_pf.o`
    - `CONFIG_QLCNIC_DCB` adds `qlcnic_dcb.o`
- Dependencies: Kconfig symbols control whether the module exists at all and whether SR-IOV/DCB support is compiled in.
- Integration role: this file shows that 83xx code is part of the main `qlcnic` build, not a separate module, and that some runtime paths in the headers/C files only exist when SR-IOV or DCB is enabled at build time.
- Risks:
  - Research on behavior must account for conditional compilation: PF SR-IOV code and DCB code may be absent from a given build.
  - Object inclusion order is fixed here; symbol availability assumptions should match that composition.
- Study notes: this is the quickest map of the subsystem split: generic driver core, 83xx-specific code, virtualization support, sysfs, and dump support.
