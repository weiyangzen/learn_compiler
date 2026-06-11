# Research: sources/bpf-next/tools/testing/selftests/clone3/clone3_cap_checkpoint_restore.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/clone3/clone3_cap_checkpoint_restore.c`
Purpose: verifies `CLONE_SET_TID` privilege gating and explicit reliance on `CAP_CHECKPOINT_RESTORE` after dropping root UID/GID. Important symbols: `set_capability()` manually edits libcap data words to add capability 40, `call_clone3_set_tid()`, and the single `TEST(clone3_cap_checkpoint_restore)` harness case. Dependencies: libcap, `prctl(PR_SET_KEEPCAPS)`, `clone3_selftests.h`, root start privileges, and kernel support for `CAP_CHECKPOINT_RESTORE`. Integration role: checks a security-sensitive ABI boundary: non-root with preserved capability should succeed where plain non-root gets `-EPERM`. Risks: capability handling depends on libcap internal layout via cast to `struct libcap`; that is deliberate but brittle. Study notes: the test first confirms failure after dropping UID/GID, then re-applies capabilities and expects success on the same recycled PID.
