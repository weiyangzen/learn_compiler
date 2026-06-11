# Research: sources/binutils-gdb/gdb/aarch64-fbsd-tdep.h

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch64-fbsd-tdep.h`
Purpose: FreeBSD/AArch64 regset constants and extern declarations shared between native/core-file code and the ABI implementation.

Important symbols/configuration:
- `AARCH64_FBSD_SIZEOF_GREGSET`, `AARCH64_FBSD_SIZEOF_FPREGSET`, `AARCH64_FBSD_SIZEOF_TLSREGSET`.
- Extern regsets: `aarch64_fbsd_gregset`, `aarch64_fbsd_fpregset`, `aarch64_fbsd_tls_regset`.

Dependencies/integration role: includes `regset.h`; used by FreeBSD native code to size and identify `.reg`, `.reg2`, and `.reg-aarch-tls` data.

Risks: size macros encode ABI packing assumptions (`34 * X_REGISTER_SIZE`, `33 * V_REGISTER_SIZE`); any kernel layout change requires coordinated updates.

Study notes: this header is the compact ABI contract between regset producers/consumers.
