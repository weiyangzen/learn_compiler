# Research: sources/elfutils/backends/aarch64_init.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_init.c`
Purpose: registers the full AArch64 backend hook set in `aarch64_init()`: relocations, register info, core notes, simple reloc typing, return-value ABI, dynamic tag/section helpers, ABI CFI, sample/tid register fetch, cached perf register mapping, and unwinding. It also sets `frame_nregs = 97` and perf frame masks.

Dependencies: `common-reloc.c`, `libebl_PERF_FLAGS.h`, and all AArch64 hook implementations. Integration role: the backend entrypoint wiring architecture-specific behavior into `Ebl`.

Risks/study notes: comments explain the 97-register frame model; that number must stay consistent with `aarch64_register_info()` and sampling code. The perf mask currently ORs ARM compat bits, which is intentional but a potential subtlety.
