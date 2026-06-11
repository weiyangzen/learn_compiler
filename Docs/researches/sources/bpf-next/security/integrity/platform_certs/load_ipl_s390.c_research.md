# Research: sources/bpf-next/security/integrity/platform_certs/load_ipl_s390.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/integrity/platform_certs/load_ipl_s390.c`
- Purpose: s390-specific late init loader for certificates stored in the IPL report.
- Important symbols: `load_ipl_certs()` walks a length-prefixed blob at `ipl_cert_list_addr` and feeds each cert to `add_to_platform_keyring()`.
- Dependencies/config: depends on s390 boot data globals and platform keyring loader.
- Integration role: architecture-specific trust bootstrap into the platform keyring.
- Risks/study notes: parsing is minimal and assumes the firmware-provided list is well-formed; no explicit bounds check on each `len` beyond the enclosing `end` pointer walk.
