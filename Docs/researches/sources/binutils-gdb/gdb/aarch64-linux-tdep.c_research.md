# Research: sources/binutils-gdb/gdb/aarch64-linux-tdep.c

Source group: `group-000273-6b469ffa4839`
Grouped report: `Docs/researches/groups/group-000273-6b469ffa4839_research.md`

## `sources/binutils-gdb/gdb/aarch64-linux-tdep.c`
Purpose: Linux OSABI layer for AArch64 in GDB. This file wires Linux-specific unwinding, core-file register notes, TLS lookup, SystemTap operand parsing, syscall canonicalization for record/replay, MTE/GCS helpers, and ABI hook registration.

Important symbols/configuration:
- Signal-frame layout constants such as `AARCH64_RT_SIGFRAME_UCONTEXT_OFFSET`, `AARCH64_SIGCONTEXT_RESERVED_OFFSET`, and per-context magic values like `AARCH64_SVE_MAGIC`, `AARCH64_ZA_MAGIC`, `AARCH64_GCS_MAGIC`, `AARCH64_FPMR_MAGIC`.
- `struct aarch64_linux_sigframe` is the central parsed model for Linux signal trampolines, including optional SVE/SME/SME2/TLS/GCS/FPMR payload locations and feature flags.
- `aarch64_linux_read_signal_frame_info` parses the reserved `sigcontext` extension chain, including `extra_context` redirection, then validates illegal combinations such as ZT without ZA.
- `aarch64_linux_sigframe_init` and `aarch64_linux_sigframe_prev_arch` drive unwinding. They restore GPRs, FPSIMD, SVE, SME/ZA/ZT, TPIDR2, GCS, FPMR, and synthesize a previous-frame `gdbarch` when vector lengths differ.
- Regset/core-note helpers: `aarch64_linux_iterate_over_regset_sections`, `aarch64_linux_core_read_description`, `aarch64_use_target_description_from_corefile_notes`, and the SVE/SSVE/ZA/ZT supply/collect functions.
- Linux extras: `aarch64_linux_get_tls_dtv_addr`, `aarch64_linux_tagged_address_p`, GCS shadow-stack hooks, MTE memtag section create/fill/decode helpers, and `aarch64_linux_report_signal_info`.
- Process record/replay pieces: visible syscall enum, `aarch64_canonicalize_syscall`, `aarch64_linux_get_syscall_number`, `aarch64_linux_syscall_record`, and the large `aarch64_linux_record_tdep` ABI-size table.
- `aarch64_linux_init_abi` is the integration point registering all hooks on the architecture.

Dependencies:
- Heavy coupling to generic GDB arch/unwind/regcache APIs (`gdbarch`, `trad_frame`, `tramp_frame`, `regset`, `record-full`, `linux-record`).
- AArch64 feature/model helpers from `aarch64-tdep.h` and `arch/aarch64-*` headers for SVE/SME/MTE/PAuth/GCS/FPMR.
- Linux ABI/kernel note conventions via BFD sections and auxv (`bfd_get_section_by_name`, `linux_get_hwcap`, `linux_get_hwcap2`).
- TLS uses SVR4/glibc/musl helpers.

Integration role:
- This is the Linux personality for AArch64 GDB. It bridges kernel/user ABI details into GDB’s abstract register, unwinder, corefile, and process-record interfaces.
- It also mediates dynamic architectural shape: SVE/SME vector lengths can vary per frame or per core file, so this file reconstructs the correct target description instead of trusting fixed notes.

Risks:
- The file hard-codes kernel signal-frame and note layouts; kernel ABI drift would break unwinding or core-note decoding.
- Optional-feature interactions are subtle: SVE vs SSVE, ZA vs ZT, GCS partial contexts, big-endian SIMD byte order, and target-description selection all have correctness traps.
- Several code paths trust size/header fields from target/core data; malformed inputs can trigger warnings/errors or partial register availability.
- The selftest appears to contain an assignment in `SELF_CHECK (addr = ...)` rather than a comparison, so the test may not validate what it intends.
- `std::pow` is used for ZA byte sizes; that is unusual for integer sizing and worth checking for type/rounding assumptions, even though current sizes are small.

Study notes:
- Read in layers: signal unwinding first, then regset/core-note handling, then record/replay and MTE/GCS/TLS hooks.
- Track `tdep->has_*` gates carefully; most behavior is feature-conditional.
- The most important abstractions are “parse Linux layout into `aarch64_linux_sigframe`” and “translate between Linux note formats and GDB regcache.”
