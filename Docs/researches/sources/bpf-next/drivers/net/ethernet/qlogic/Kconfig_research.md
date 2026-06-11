# Research: sources/bpf-next/drivers/net/ethernet/qlogic/Kconfig

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/Kconfig`
- Purpose: build-time configuration menu for QLogic/Marvell Ethernet drivers under `drivers/net/ethernet/qlogic`.
- Important symbols: top-level `NET_VENDOR_QLOGIC`; driver options `QLA3XXX`, `QLCNIC`, `NETXEN_NIC`, `QED`, `QEDE`; feature toggles such as `QLCNIC_SRIOV`, `QLCNIC_DCB`, `QLCNIC_HWMON`, `QED_SRIOV`.
- Dependencies: mostly `PCI`; some entries select `FW_LOADER`, `ZLIB_INFLATE`, `CRC8`, `CRC32`, `NET_DEVLINK`, or depend on `DCB`, `PCI_IOV`, `PTP_1588_CLOCK_OPTIONAL`.
- Integration role: feeds the `Makefile` object selection and determines which subdirectories/drivers are even visible to the kernel config system.
- Risks: several feature booleans default to `y` under their parent, so enabling a driver can implicitly enable extra functionality unless a config explicitly turns it off; hidden bools like `QED_LL2` rely on other Kconfig logic not shown here.
- Study notes: `NET_VENDOR_QLOGIC` is only a menu gate; the help text explicitly says it mainly controls whether the child questions are asked.
