# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-util.h

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-util.h`
- Purpose: shared syscall numbers, prctl constants, token encodings, and tiny inline assembly helpers for GCS tests.
- Important symbols: `PR_*_SHADOW_STACK_STATUS`, `SHADOW_STACK_SET_{TOKEN,MARKER}`, `GCS_CAP_*`, `get_gcspr()`, `gcsss1()`, `gcsss2()`, `chkfeat_gcs()`.
- Dependencies: included by both nolibc and libc-based GCS tests.
- Integration role: central ABI shim for GCS-specific instructions and constants, similar in importance to `sme-inst.h` for SME.
- Risks/study notes: raw encodings and system-register selections are architecture-critical; `chkfeat_gcs()` uses `hint #0x28` directly, so assembler/toolchain support is bypassed intentionally.
