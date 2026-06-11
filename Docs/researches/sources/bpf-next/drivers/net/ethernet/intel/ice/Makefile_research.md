# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/Makefile

Source group: `group-002493-1251688c7ceb`
Grouped report: `Docs/researches/groups/group-002493-1251688c7ceb_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/Makefile`
- Purpose: kbuild recipe for the sibling Intel `ice` driver, listing object composition and config-gated source inclusion.
- Important symbols/configuration: `obj-$(CONFIG_ICE) += ice.o`; `ice-$(CONFIG_PTP_1588_CLOCK) += ice_ptp.o ice_ptp_hw.o ice_dpll.o ice_tspll.o`; additional feature gates for SR-IOV, DCB, XDP sockets, switchdev, GNSS, and hwmon.
- Dependencies/configuration: uses standard kernel kbuild variables and `subdir-ccflags-y += -I$(src)`.
- Integration role: build-system evidence that Intel Ethernet drivers in this tree treat PTP as a config-gated feature set; useful context when comparing iavf’s own `CONFIG_PTP_1588_CLOCK` guards.
- Risks: none in runtime logic here, but object lists are ABI/build critical; misplaced config gating would change feature presence in the built module.
- Study notes: this file is only build metadata for `ice`, not `iavf`, so it is contextual rather than directly part of the VF datapath/control flow above.
