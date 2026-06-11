# Research: sources/bpf-next/security/integrity/ima/Kconfig

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/Kconfig`
- Defines the build-time feature surface for IMA: core enablement, default template/hash selection, runtime policy mutation, appraisal, keyrings, kexec list carryover, and secure/trusted boot behavior.
- Core knobs with large behavioral impact are `IMA_MEASURE_PCR_IDX` (default PCR 10), `IMA_DEFAULT_TEMPLATE` (`ima-ng` or `ima-sig`), `IMA_DEFAULT_HASH`, `IMA_APPRAISE*`, `IMA_KEXEC`, `IMA_DISABLE_HTABLE`, and `IMA_KEXEC_EXTRA_MEMORY_KB`.
- Dependencies tie IMA to TPM, crypto, audit, securityfs, asymmetric key support, and selected LSMs; many options are conditional on built-in crypto algorithms (`CRYPTO_SHA256=y`, etc.), not modules.
- Integration role: this file determines which `.c` units are compiled, whether policy can be read/written, whether signatures or modsig are accepted, and whether boot-time architecture policy or X.509 loading is active.
- Risks/study notes: many options can make a system unbootable or break module/firmware/kexec loading if signatures are required but keys or signatures are absent; `IMA_WRITE_POLICY` changes policy semantics from one-shot to append-only FIFO evaluation.
