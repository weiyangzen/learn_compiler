# Research: sources/bpf-next/drivers/crypto/ccree/cc_debugfs.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_debugfs.c`
- Purpose: provides debugfs visibility into CryptoCell registers and a few runtime properties.
- Important symbols: global `cc_debugfs_dir`, per-device `regs` and `version` regsets, and `cc_debugfs_init()/fini()` for lifecycle.
- Dependencies: Linux `debugfs`, register offsets/macros from `cc_driver.h`, and hardware revision fields from `cc_drvdata`.
- Integration role: initialized during probe after basic register setup, giving operators a lightweight inspection surface without affecting crypto execution paths.
- Risks/study notes: version register selection changes across hardware revisions; failure to allocate the secondary version regset is intentionally non-fatal; the root debugfs directory is global, while device subdirs are per-instance.
