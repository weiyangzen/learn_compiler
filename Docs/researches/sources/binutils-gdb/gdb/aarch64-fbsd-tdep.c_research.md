# Research: sources/binutils-gdb/gdb/aarch64-fbsd-tdep.c

Source group: `group-000272-60f4a37a7f58`
Grouped report: `Docs/researches/groups/group-000272-60f4a37a7f58_research.md`

## `sources/binutils-gdb/gdb/aarch64-fbsd-tdep.c`
Purpose: FreeBSD/AArch64 target-dependent ABI glue: register maps/regsets, signal-frame unwinding, core-file regset enumeration, TLS access, and OSABI initialization.

Important symbols/configuration:
- Regcache maps: `aarch64_fbsd_gregmap`, `aarch64_fbsd_fpregmap`, `aarch64_fbsd_tls_regmap`.
- Signal-frame constants: `AARCH64_SIGFRAME_UCONTEXT_OFFSET`, `AARCH64_UCONTEXT_MCONTEXT_OFFSET`, `AARCH64_MCONTEXT_FPREGS_OFFSET`, `AARCH64_MCONTEXT_FLAGS_OFFSET`, `AARCH64_MCONTEXT_FLAG_FP_VALID`.
- Unwinder: `aarch64_fbsd_sigframe_init` plus `aarch64_fbsd_sigframe` instruction pattern for `sigreturn`.
- Regsets: `aarch64_fbsd_gregset`, `aarch64_fbsd_fpregset`, `aarch64_fbsd_tls_regset`; TLS supply/collect rebases through `tdep->tls_regnum_base`.
- Core/native integration: `aarch64_fbsd_iterate_over_regset_sections`, `aarch64_fbsd_core_read_description`.
- TLS access: `aarch64_fbsd_get_thread_local_address`.
- ABI hook: `aarch64_fbsd_init_abi`.

Dependencies: `gdbarch`, `fbsd-tdep`, `aarch64-tdep`, `solib-svr4`, `target`, `trad-frame`, `tramp-frame`, `extract-store-integer`, `inferior`, and BFD section lookup.

Integration role:
- Defines the register set layout consumed by native FreeBSD code and core-file readers.
- Installs FreeBSD-specific unwinding and shared-library behavior.
- Enables TLS lookups only when the chosen AArch64 feature set includes TLS support.

Risks:
- Signal-frame offsets are hard-coded ABI knowledge; kernel/userland layout drift would break unwinding.
- TLS regset handling assumes a single `tpidr` register and correct `tls_regnum_base`.
- `target_fetch_registers` is called during TLS-address resolution, so TLS access depends on live register fetch succeeding.

Study notes: this is the ABI-definition half of FreeBSD support; pair it with `aarch64-fbsd-nat.c` to see kernel transport vs architectural meaning.
