# Research: sources/bpf-next/drivers/nvme/host/Makefile

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/host/Makefile`
- Purpose: build rules for host-side NVMe components.
- Important symbols/config: composes `nvme-core.o`, `nvme.o`, `nvme-fabrics.o`, transport modules, `nvme-apple.o`; `nvme-core-y` conditionally adds verbose errors, tracing, multipath, ZNS, hwmon, and host auth.
- Dependencies/integration: maps Kconfig options directly to compilation units.
- Risks/study notes: `auth.o` is linked into `nvme-core` only when `CONFIG_NVME_HOST_AUTH` is enabled, so host auth is a core extension, not a separate module.
