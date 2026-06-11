# Research: sources/bpftrace/tests/unstable_feature.cpp

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/bpftrace/tests/unstable_feature.cpp`
Purpose: verifies the unstable-feature analysis pass respects config flags and emits warnings/errors for gated features. `test()` builds a minimal parse + config + unstable-feature pipeline and checks diagnostics content.

Dependencies: `CreateParsePass()`, `CreateConfigPass()`, `CreateUnstableFeaturePass()`, mock `BPFtrace`, and gtest/gmock string matching. Integration role: ties feature usage in source syntax (`tseries`, address-of, optionally `dw_ustack`) to config enforcement.

Risks/study notes: the expected messages are user-facing and string-sensitive. Conditional coverage under `#ifdef HAVE_DW_UNWIND` means behavior differs by build configuration.
