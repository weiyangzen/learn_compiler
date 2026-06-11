# Research: sources/bpf-next/fs/hpfs/Kconfig

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/Kconfig`
- Purpose: configuration entry for HPFS filesystem support.
- Important symbols/configuration: `config HPFS_FS`, `depends on BLOCK`, `select BUFFER_HEAD`, `select FS_IOMAP`, module name `hpfs`.
- Dependencies: block device support plus buffer-head and iomap infrastructure.
- Integration role: enables the HPFS driver and declares its core kernel subsystem requirements.
- Risks/study notes: write support is advertised in help text; given the age and complexity of later code, this configuration is not just read-only plumbing.
