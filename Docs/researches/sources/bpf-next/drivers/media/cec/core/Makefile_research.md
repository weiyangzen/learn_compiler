# Research: sources/bpf-next/drivers/media/cec/core/Makefile

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/Makefile`
- Purpose: builds the CEC core module/library object set.
- Important symbols/config: base `cec-objs := cec-core.o cec-adap.o cec-api.o`; optional additions `cec-notifier.o`, `cec-pin.o`, `cec-pin-error-inj.o`; final target `cec.o` behind `CONFIG_CEC_CORE`.
- Dependencies/integration: `CONFIG_CEC_NOTIFIER`, `CONFIG_CEC_PIN`, and `CONFIG_CEC_PIN_ERROR_INJ` extend the core with connector-notification and software pin-engine functionality.
- Risks/study notes: pin error injection is a compile-time augmentation of the same core object, not a separate driver.
