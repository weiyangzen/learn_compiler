# Research: sources/binutils-gdb/gdb/aarch32-linux-nat.h

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch32-linux-nat.h`
Purpose: declarations for the AArch32/Linux regcache marshalling helpers.

Important symbols/configuration: exposes four functions for GP and VFP supply/collect, with `arm_apcs_32` and `vfp_register_count` as the key control inputs.

Dependencies/integration role: included by `aarch64-linux-nat.c`; it provides the shared compat-mode interface between ARM register-layout knowledge and Linux native ptrace code.

Risks: no local includes or forward declarations beyond opaque use; consumers must already have `regcache`, `uint32_t`, and `gdb_byte` types visible through prior includes.

Study notes: minimal header, but the API shape shows that AArch32 support is intentionally factored as reusable helpers rather than a separate Linux nat target implementation.
