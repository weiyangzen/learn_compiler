# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/Makefile

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/Makefile`
- Purpose: build manifest for the Intel Adaptive VF driver.
- Important symbols/config: `obj-$(CONFIG_IAVF) += iavf.o`; `iavf-y` lists the core object set (`main`, `ethtool`, `virtchnl`, `fdir`, `adv_rss`, `txrx`, `common`, `adminq`); `iavf-$(CONFIG_PTP_1588_CLOCK)` conditionally adds `iavf_ptp.o`.
- Dependencies/config: injects `-I$(src)` into both `ccflags-y` and `subdir-ccflags-y`, so in-tree headers are expected to be locally resolvable.
- Integration role: tells Kbuild how the VF driver is assembled and which features are conditionally compiled.
- Risks: object ordering matters for symbol resolution only indirectly, but missing/conditional objects can silently drop feature support such as PTP.
- Study notes: use this file to scope the VF-side code surface; it confirms that `adv_rss`, `virtchnl`, and `adminq` are first-class subsystems.
