# Research: sources/bpf-next/drivers/scsi/isci/Makefile

Source group: `group-003213-8d8987deb794`
Grouped report: `Docs/researches/groups/group-003213-8d8987deb794_research.md`

## `sources/bpf-next/drivers/scsi/isci/Makefile`
- Purpose: kbuild manifest for the Intel C600 `isci` SAS controller driver.
- Important symbols/configuration: `obj-$(CONFIG_SCSI_ISCI) += isci.o` gates the driver on kernel config; `isci-objs := ...` lists the objects linked into the single `isci.o` composite.
- Dependencies/integration: build order shows the module is split across controller init/startup (`init.o`, `host.o`), PHY/port/device/request logic, remote node management, unsolicited frame handling, and option ROM probing.
- Risks: trailing backslash after `port_config.o` means the snippet is incomplete or relies on a following line outside the prompt; analysis should not assume the final object list ends here.
- Study notes: use this file to bound the subsystem. `host.o`, `phy.o`, `port.o`, `remote_device.o`, and `request.o` are the main runtime paths.
