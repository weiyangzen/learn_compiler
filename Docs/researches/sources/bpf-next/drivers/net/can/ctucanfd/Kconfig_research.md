# Research: sources/bpf-next/drivers/net/can/ctucanfd/Kconfig

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/ctucanfd/Kconfig`
Build-time configuration for the CTU CAN FD family: one common core symbol plus PCI and platform wrappers. `CAN_CTUCANFD_PCI` depends on `PCI`; `CAN_CTUCANFD_PLATFORM` depends on `HAS_IOMEM && OF`; both select `CAN_CTUCANFD`. Integration role is purely Kbuild/Kconfig gating, and the help text documents expected deployment targets rather than driver behavior. Study note: the split cleanly mirrors the shared `ctucan_probe_common()` model in code.
