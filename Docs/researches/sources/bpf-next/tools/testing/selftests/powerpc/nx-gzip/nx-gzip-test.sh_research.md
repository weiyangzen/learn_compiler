# Research: sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/nx-gzip-test.sh

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/nx-gzip/nx-gzip-test.sh`
End-to-end functional script for the NX gzip samples: checks `/dev/crypto/nx-gzip` writability, generates random files of multiple sizes, compresses with `gzfht_test`, decompresses with `gunz_test`, and repeats in 16 parallel jobs. Dependencies are the built binaries and kernel/device support; study note is that it validates pipeline interoperability, not byte-for-byte output comparison against a reference implementation.
