# Research: sources/bpf-next/arch/sparc/include/asm/checksum_32.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/checksum_32.h`
Purpose: SPARC32 inline checksum API for IPv4/IPv6 and copy+checksum paths. Important symbols: `csum_partial`, `csum_partial_copy_nocheck`, `ip_fast_csum`, `csum_fold`, `csum_tcpudp_magic`, `csum_ipv6_magic`, `csum_add`. Dependencies: user access checks, external `__csum_partial_copy_sparc_generic`, SPARC inline asm. Integration role: performance-sensitive network stack checksumming. Risks/study notes: many routines assume alignment/even-length conventions; copy helpers return `0` on failed `access_ok`, not `-EFAULT`, so callers must follow checksum API conventions.
