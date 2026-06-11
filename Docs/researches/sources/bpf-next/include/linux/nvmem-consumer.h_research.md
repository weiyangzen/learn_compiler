# Research: sources/bpf-next/include/linux/nvmem-consumer.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvmem-consumer.h`
- Purpose: consumer-side API for the NVMEM framework.
- Important symbols/config: `struct nvmem_cell_lookup`, notifier event enums (`NVMEM_ADD`, `NVMEM_CELL_ADD`, etc.), cell-based getters/readers/writers, direct device read/write APIs, lookup registration, notifiers, and OF helpers; almost all APIs have `CONFIG_NVMEM` and `CONFIG_OF` stub fallbacks.
- Dependencies/integration: depends on `notifier.h`, device model, and provider-side cell/device concepts; consumers use this to read named fuses/EEPROM/OTP cells without provider-specific code.
- Risks/study notes: callers must be prepared for `ERR_PTR(-EOPNOTSUPP)` or `-EOPNOTSUPP` in config-disabled builds; notification consumers rely on the generic notifier-chain semantics from `notifier.h`.
