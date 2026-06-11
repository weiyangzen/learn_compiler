# Research: sources/bpf-next/tools/usb/usbip/src/usbip_attach.c

Source group: `group-004680-51329fb491e3`
Grouped report: `Docs/researches/groups/group-004680-51329fb491e3_research.md`

## `sources/bpf-next/tools/usb/usbip/src/usbip_attach.c`
**Purpose:** client-side implementation of `usbip attach`, importing a remote device and attaching it to local `vhci_hcd`. **Important symbols:** `record_connection()`, `import_device()`, `query_import_device()`, `attach_device()`, CLI parsing for `-r/-b/-d`. **Dependencies/integration:** uses usbip network PDUs, vhci attach helpers, and writes per-port state files under `VHCI_STATE_PATH`. **Risks/study notes:** `--device` and `--busid` are treated as synonyms in this code path; attach state is recorded after import, so failure there leaves an attached device without userspace bookkeeping.
