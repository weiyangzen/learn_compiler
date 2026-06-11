# Research: sources/bpf-next/drivers/scsi/lpfc/Makefile

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/Makefile`
Purpose: Kbuild definition for the `lpfc` Fibre Channel HBA driver.

Important symbols/configuration:
- `ccflags-$(GCOV) := -fprofile-arcs -ftest-coverage` and `-O0`: enables coverage instrumentation when `GCOV` is set.
- `ifdef WARNINGS_BECOME_ERRORS` adds `-Werror`.
- `obj-$(CONFIG_SCSI_LPFC) := lpfc.o`: builds a single aggregated module/object when the config is enabled.
- `lpfc-objs := ...`: object list merged into `lpfc.o`, including SCSI, NVMe, target, debugfs, and discovery sources.

Dependencies:
- Kernel Kbuild config symbols `CONFIG_SCSI_LPFC`, `GCOV`, and optional `WARNINGS_BECOME_ERRORS`.

Integration role:
- Defines build composition and compile flags only; the object list shows the driver spans memory, SLI transport, CT/ELS, discovery, SCSI, attributes, virtualization, debugfs, and NVMe/NVMe-target support.

Risks:
- `-Werror` can make toolchain-version drift a build blocker.
- GCOV forces `-O0`, which materially changes timing/layout for debugging or perf-sensitive repros.

Study notes:
- The object list is a useful subsystem map for `lpfc`; `lpfc.h` is shared state across most of these compilation units.
