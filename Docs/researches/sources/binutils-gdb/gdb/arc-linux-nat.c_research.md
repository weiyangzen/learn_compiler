# Research: sources/binutils-gdb/gdb/arc-linux-nat.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-linux-nat.c`
- Implements the native GNU/Linux ARC target by subclassing `linux_nat_target` as `arc_linux_nat_target`.
- Register access uses `PTRACE_GETREGSET`/`PTRACE_SETREGSET` for `NT_PRSTATUS` in `fetch_gregs`/`store_gregs`, and conditionally for `NT_ARC_V2` in `fetch_v2_regs`/`store_v2_regs` when host headers expose ARCv2 support.
- `fill_gregset`/`supply_gregset` and the FP no-op stubs are exported for `proc-service.c` / `libthread_db` style integration; `ps_get_thread_area` implements TLS lookup for thread debugging.
- `low_prepare_to_resume` is the key ARC-specific native workaround: it invalidates and rewrites PC in the regcache so GDB will force a write back, ensuring kernel `ERET` state is updated before resume.
- Dependencies include `linux-nat.h`, ptrace, ARC regset helpers from `arc-linux-tdep.c`, `arc-tdep.h`, and proc-service interfaces.
- Risks/study notes: ARCv2 register support is compile-time gated by host build headers, so debugger capability can vary by build environment; the forced-PC-write resume hack is necessary but fragile and signals a mismatch between architectural stop state and Linux resume semantics.
