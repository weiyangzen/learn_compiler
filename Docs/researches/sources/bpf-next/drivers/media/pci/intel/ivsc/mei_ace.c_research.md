# Research: sources/bpf-next/drivers/media/pci/intel/ivsc/mei_ace.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ivsc/mei_ace.c`
- Purpose: MEI client for the IVSC Algorithm Context Engine, responsible for switching camera sensor ownership between IVSC firmware and host.
- Key symbols/config: command/notification wire formats are packed bitfields (`ace_cmd_hdr`, `ace_notif_hdr`); `mei_ace_send()` enforces one in-flight command using `completion` plus `mutex`; probe fetches firmware ID, sets up a runtime-PM device link to the CSI client, and schedules work to switch ownership to host and clear ACPI dependencies.
- Dependencies/integration/risks: depends on MEI CL bus, ACPI, runtime PM, and sibling CSI device discovery via UUID-derived child name; the device-link code stores `csi_dev` after `put_device(csi_dev)`, so lifetime assumptions deserve review; ownership changes are used during runtime suspend/resume, so failed MEI transactions directly affect sensor availability.
