# Research: sources/bpf-next/fs/exfat/Kconfig

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/Kconfig`
- Purpose: kernel config surface for exFAT support.
- Important configuration: `CONFIG_EXFAT_FS` is tristate and selects `BUFFER_HEAD`, `NLS`, and `LEGACY_DIRECT_IO`; `CONFIG_EXFAT_DEFAULT_IOCHARSET` defaults to `"utf8"` and only exists when exFAT is enabled.
- Integration role: determines whether the filesystem is built at all and which legacy/block/NLS infrastructure is available to the implementation.
- Risks/study notes: charset behavior is mount-option overrideable, so the Kconfig default is only the baseline; dependence on `LEGACY_DIRECT_IO` matches the address-space ops in later files.
