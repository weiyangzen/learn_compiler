# Research: sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/papr_sysparm.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_sysparm/papr_sysparm.c`
Device-interface test suite for `/dev/papr-sysparm`: covers open/close, a known valid GET (`parameter = 20`), known-invalid GET (`UINT32_MAX` expecting `EOPNOTSUPP`), bad-pointer `EFAULT`, non-settable `EPERM`, and read-only-fd `EBADF`. Important structure is `struct sysparm_test sysparm_tests[]`; study note is that the suite is ABI/error-contract oriented, not firmware-data-content oriented.
