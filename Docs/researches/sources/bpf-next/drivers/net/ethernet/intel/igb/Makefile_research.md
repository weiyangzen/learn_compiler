# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/Makefile

Source group: `group-002513-6677f7d11ece`
Grouped report: `Docs/researches/groups/group-002513-6677f7d11ece_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/Makefile`
- Purpose: kbuild manifest for the `igb` driver object.
- Important symbols/configuration: `obj-$(CONFIG_IGB) += igb.o`; the composite object is built from core MAC/NVM/PHY sources plus feature files such as `igb_ptp.o`, `igb_hwmon.o`, and `igb_xsk.o`.
- Dependencies: build is gated by kernel config `CONFIG_IGB`.
- Integration role: defines the compilation unit set for the Intel 82575/82576/82580/i350/i210/i211 shared driver.
- Risks/study notes: `igb_xsk.o` is always part of `igb-y` once `CONFIG_IGB` is on, so AF_XDP support is compiled into the driver rather than split by a secondary config here.
