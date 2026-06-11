# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_pci.c`
- Purpose: fake-device parameter generation and description utilities for platform/IP/PCI-ID-oriented KUnit tests, plus fake Xe device initialization.
- Important symbols: `xe_pci_fake_data_desc()`, `xe_pci_graphics_ip_gen_param()`, `xe_pci_media_ip_gen_param()`, `xe_pci_id_gen_param()`, `xe_pci_fake_device_init()`, `xe_pci_live_device_gen_param()`.
- Dependencies: PCI ID tables, device/subplatform descriptors, IP tables, static stubs for `read_gmdid` and tile-count probe.
- Integration role: foundational test plumbing for most fake-device suites and for iterating live devices.
- Risks: this code mirrors driver probe assumptions; stale tables or changed init order can break many tests at once. `xe_pci_live_device_gen_param()` manipulates device refs and must match driver core rules.
- Study notes: `xe_pci_fake_device_init()` is the critical adapter from a small fake-data struct into a minimally initialized `xe_device`.
