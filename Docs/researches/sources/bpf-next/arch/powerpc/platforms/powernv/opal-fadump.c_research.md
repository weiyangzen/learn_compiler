# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-fadump.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-fadump.c`
- Purpose: Firmware-assisted dump integration for OPAL MPIPL, covering both preserve-only mode and full registration/processing mode.
- Important symbols/config: two large build-time branches split on `CONFIG_PRESERVE_FA_DUMP`; full mode defines `opal_fadump_ops` with metadata setup, registration/unregistration, invalidate, CPU-note construction, trigger, and DT scan.
- Dependencies/integration: heavily uses OPAL MPIPL tag/update/reboot APIs, flat device tree scanning, generic fadump infrastructure (`fw_dump`, note builders, elfcore updates), and CPU-state parsing helpers from `opal-fadump.h`.
- Risks/study notes: registration is incremental and may partially succeed until firmware region limits are reached; processing tolerates newer metadata versions with warnings. The core study path is the relationship between registered boot-memory regions, preserved metadata tags, and later CPU-note reconstruction in the capture kernel.
