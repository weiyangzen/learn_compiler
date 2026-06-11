# Research: sources/bpf-next/drivers/gpu/drm/drm_pci.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_pci.c`
- Purpose: minimal PCI-specific helpers for DRM bus ID exposure.
- Important symbols: `drm_get_pci_domain()` preserves legacy userspace behavior by hiding PCI domain on most architectures for interface versions `< 1.4`; `drm_pci_set_busid()` formats `master->unique` as `pci:dddd:bb:dd.f`.
- Dependencies/configuration: depends on PCI core and DRM master/auth structures. Behavior varies by architecture due to the `__alpha__` special case.
- Integration role: fills the legacy DRM master bus ID string used by userspace compatibility paths.
- Risks: legacy interface-version handling is intentionally “busticated”; drivers/userspace relying on old interface versions see domain `0` even on multi-domain systems.
- Study notes: this file is narrow and purely compatibility-oriented; no broader PCI probe/remove logic lives here.
