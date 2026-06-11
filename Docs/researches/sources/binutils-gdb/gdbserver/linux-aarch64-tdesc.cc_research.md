# Research: sources/binutils-gdb/gdbserver/linux-aarch64-tdesc.cc

Source group: `group-000405-8f9940ee7eb6`
Grouped report: `Docs/researches/groups/group-000405-8f9940ee7eb6_research.md`

## `sources/binutils-gdb/gdbserver/linux-aarch64-tdesc.cc`
- Constructs and caches Linux AArch64 target descriptions keyed by `aarch64_features`.
- Validates `features.vq` and `features.svq` against `AARCH64_MAX_SVE_VQ`, creates descriptions with `aarch64_create_target_description(features)`, and configures expedited registers starting with `x29`, `sp`, `pc`, optionally `vg`/`svg`.
- Depends on `gdb::unordered_map`, `arch/aarch64.h`, and target-description helpers from `tdesc.h`.
- Integration role: shared by gdbserver and IPA to materialize a feature-accurate register schema for AArch64 tasks, including scalable vector/matrix extensions.
- Risks/study notes: cache lifetime is function-local static to avoid global-initialization issues when called from IPA constructors.
