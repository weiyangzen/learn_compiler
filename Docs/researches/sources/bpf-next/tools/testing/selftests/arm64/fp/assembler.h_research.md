# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/assembler.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/assembler.h`
Purpose: macro library for the arm64 FP assembly tests. Important symbols are loop/codegen helpers (`_for`, `define_accessor`, `function`), the literal-string `puts` macro, and `enable_gcs` for toggling guarded control stack via `prctl`. Integration role: shared metaprogramming layer used to keep the many assembly tests compact and parameterized. Study note: the GCS support macro shows this header is broader than pure FP utilities and is used for newer arm64 control-flow features too.
