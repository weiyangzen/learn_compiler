# Research: sources/bpf-next/security/integrity/ima/ima_main.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_main.c`
- Main orchestration file: parses boot params, registers LSM hooks, drives file/buffer measurement/appraisal/audit, and exports hash query helpers.
- `process_measurement()` is the central file-based state machine. It resolves policy via `ima_get_action()`, obtains `iint`, handles read/write violations, reacts to inode/xattr/metadata changes, reads xattrs/modsigs, collects hashes, stores measurements, appraises, audits, and enforces write denial for signed files.
- LSM hook implementations include exec/mmap/open/tmpfile/mknod/read-file/load-data paths, plus `process_buffer_measurement()` for key, kexec cmdline, and critical-data measurement. Exported APIs are `ima_file_hash()`, `ima_inode_hash()`, and `ima_measure_critical_data()`.
- Integration role: this is the glue among policy, appraisal, queueing, templates, crypto, and audit subsystems, and it installs the main `DEFINE_LSM(ima)` registration.
- Risks/study notes: the logic is heavily stateful and lock-sensitive (`inode_lock`, `iint->mutex`, atomic bits); appraisal enforcement returns `-EACCES` only at the outer boundary even when internal helpers return integrity status codes; `ima_hash=` and template selection interact, especially for the legacy `ima` template.
