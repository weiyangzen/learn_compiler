# Research: sources/bpf-next/drivers/bcma/bcma_private.h

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/bcma_private.h`
- Purpose: private BCMA subsystem header for internal prototypes, logging helpers, and config-based stubs.
- Important symbols/config: `bcma_err/warn/info/debug` macros, internal function declarations for bus/core/chipcommon/PMU/host/gpio/MIPS support, many `#ifdef CONFIG_*` inline fallbacks.
- Dependencies: public `<linux/bcma/bcma.h>`, delay helpers, platform-device declarations for flash devices.
- Integration role: centralizes cross-file wiring for the BCMA implementation and hides absent-feature behavior behind stubs.
- Risks/study notes: some unsupported-feature stubs log and return success-like values (`0`) rather than hard failure, so callers must know whether “not supported” is fatal.
