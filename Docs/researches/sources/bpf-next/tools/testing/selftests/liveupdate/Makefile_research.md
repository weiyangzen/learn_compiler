# Research: sources/bpf-next/tools/testing/selftests/liveupdate/Makefile

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/liveupdate/Makefile`
- Purpose: custom build logic for liveupdate selftests with shared C utility objects and dependency generation.
- Key symbols/config: `LIB_C += luo_test_utils.c`, generated binaries `liveupdate`, `luo_kexec_simple`, `luo_multi_session`; explicit object/dependency rules and `EXTRA_CLEAN`.
- Dependencies: `../lib.mk`, kernel headers via `$(KHDR_INCLUDES)`, `-MD` dependency files.
- Integration role: extends `lib.mk` for a multi-object userspace build pattern not covered by the default one-source-per-binary rules.
- Risks/study notes: visible subset omits the actual `liveupdate` sources, so only build topology is knowable here.
