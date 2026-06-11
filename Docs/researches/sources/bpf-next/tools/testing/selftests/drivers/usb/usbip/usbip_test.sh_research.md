# Research: sources/bpf-next/tools/testing/selftests/drivers/usb/usbip/usbip_test.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/usb/usbip/usbip_test.sh`
Purpose: manual-style end-to-end smoke test for USB/IP host and VHCI workflows: bind/export/list/import/detach/unbind/module removal. Important symbols/config: requires `-b <busid>` and `-p <usbip tools path>`; loads `usbip_host` and `vhci_hcd`; exercises `src/usbip` and `src/usbipd` commands while printing expected outcomes. Dependencies: root, built usbip userspace tools, valid USB bus ID, relevant kernel modules. Integration role: operational sanity script for USB/IP tooling plus kernel module interaction. Risks/study notes: output-driven rather than assertion-driven; many steps only “expect” messages and do not fail on mismatches.
