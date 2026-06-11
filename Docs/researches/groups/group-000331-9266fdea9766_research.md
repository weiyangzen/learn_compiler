## `sources/binutils-gdb/gdb/mips-fbsd-tdep.c`
- Purpose: FreeBSD/MIPS GDB target support for core-file regsets, signal-trampoline unwinding, shared-library resolver skipping, and OS ABI initialization.
- Important symbols: `MIPS_FBSD_NUM_GREGS`/`MIPS_FBSD_NUM_FPREGS` define kernel regset sizes; `mips_fbsd_supply_*` and `mips_fbsd_collect_*` convert between FreeBSD `struct reg`/`struct fpreg` layouts and GDB `regcache`; `mips_fbsd_iterate_over_regset_sections` exposes `.reg` and `.reg2` note layouts.
- Signal handling: three trampoline descriptors (`mips_fbsd_sigframe`, `mipsn32_fbsd_sigframe`, `mips64_fbsd_sigframe`) model O32/N32/N64 sigreturn stubs via hard-coded instruction words and ABI-specific `ucontext_t` offsets; `mips_fbsd_sigframe_init`/`mips64_fbsd_sigframe_init` reconstruct saved registers from signal frames.
- Shared-library integration: `mips_fbsd_skip_solib_resolver` special-cases `_mips_rtld_bind`; `mips_fbsd_ilp32_solib_ops` and `mips_fbsd_lp64_solib_ops` override `fetch_link_map_offsets` because FreeBSD/MIPS `link_map` adds `l_off`.
- Dependencies: core GDB arch/regcache APIs, MIPS register numbering from `mips-tdep.h`, FreeBSD generic hooks from `fbsd-tdep.h`, SVR4 solib machinery from `solib-svr4.h`.
- Risks: offsets and instruction constants are ABI- and kernel-layout-sensitive; FIR handling intentionally suppresses zero values for older kernels, so a future kernel using zero legitimately would be misread; regset loops assume register numbering is contiguous through `pc`.
- Study notes: this file is the FreeBSD-side analogue of Linux/NetBSD MIPS tdep code, but it is more focused on regset/core and sigtramp decoding than native ptrace.

## `sources/binutils-gdb/gdb/mips-fbsd-tdep.h`
- Purpose: public declarations for FreeBSD/MIPS regset supply/collect helpers shared across target code.
- Important symbols: `mips_fbsd_supply_fpregs`, `mips_fbsd_supply_gregs`, `mips_fbsd_collect_fpregs`, `mips_fbsd_collect_gregs`.
- Integration role: small ABI boundary allowing other FreeBSD/MIPS code to reuse the concrete register marshaling logic without re-declaring layouts.
- Dependencies: opaque `regcache` and `size_t`; implementation is entirely in `mips-fbsd-tdep.c`.
- Risks: header exposes only function prototypes, so callers must already know the exact kernel buffer layout and `regsize`.
- Study notes: useful as the narrowest entry point if tracing how FreeBSD MIPS regsets enter or leave GDB.

## `sources/binutils-gdb/gdb/mips-linux-nat.c`
- Purpose: Linux native target backend for MIPS, covering live register access, ptrace fallbacks, target-description selection, TLS access for `libthread_db`, and hardware watchpoints.
- Important symbols: `mips_linux_nat_target` overrides `fetch_registers`, `store_registers`, `register_u_offset`, `read_description`, watchpoint APIs, and `low_new_thread`; `have_ptrace_regsets` gates `PTRACE_GETREGS`/`GETFPREGS` use vs `PTRACE_PEEKUSER`.
- Register mapping: `mips_linux_register_addr` and `mips64_linux_register_addr` translate GDB regnums to Linux ptrace slots, explicitly marking non-storable or inaccessible registers with `-1`; wrappers `supply_*gregset`/`fill_*gregset` delegate actual packing/unpacking to `mips-linux-tdep.c`.
- DSP/watchpoint logic: DSP registers may exist outside main regsets and are fetched/stored via the base `linux_nat_trad_target`; watchpoint state is mirrored in `watch_mirror`, validated/read via `mips_linux_read_watch_registers`, and propagated to all LWPs with `PTRACE_SET_WATCH_REGS`.
- Target-description integration: `read_description` probes `DSP_CONTROL` with `PTRACE_PEEKUSER` and selects among `tdesc_mips*_linux` and DSP variants, matching what the ABI layer later expects.
- Dependencies: Linux nat framework, `mips-linux-watch.h`, ptrace constants from `<asm/ptrace.h>`, register layout helpers from `mips-linux-tdep.h`, and generic GDB inferior/LWP infrastructure.
- Risks: the global `have_ptrace_regsets` cache is process-wide, so one `EIO` downgrade affects all subsequent threads/inferiors; DSP support probing is cached in a static `have_dsp`; watchpoint bookkeeping is manual linked-list state and assumes successful synchronization across all threads.
- Study notes: this file is the live-process counterpart to `mips-linux-tdep.c`; regset serialization lives there, while ptrace policy and watchpoint plumbing live here.

## `sources/binutils-gdb/gdb/mips-linux-tdep.c`
- Purpose: Linux/MIPS ABI layer for GDB, handling ELF/core regsets, signal trampolines, longjmp recovery, shared-library resolver detection, signal number translation, syscall decoding, and OS ABI registration.
- Important symbols: `mips_supply_gregset`/`mips_fill_gregset` for 32-bit gregsets; `mips64_supply_gregset`/`mips64_fill_gregset` and `mips64_supply_fpregset`/`mips64_fill_fpregset` for 64-bit-style Linux regsets; `mips_linux_iterate_over_regset_sections` publishes `.reg`/`.reg2`.
- ABI-specific control flow: `mips_linux_init_abi` switches on `MIPS_ABI_O32/N32/N64` to install longjmp readers, solib ops, sigtramp unwinders, quad-precision `long double` settings, and XML syscall tables; it also reserves `MIPS_RESTART_REGNUM` in target-described register sets.
- Signal/unwinder support: multiple `tramp_frame` definitions cover standard MIPS and microMIPS, O32 and N32/N64 layouts; `mips_linux_o32_sigframe_init` and `mips_linux_n32n64_sigframe_init` hard-code kernel `sigcontext` field offsets, including DSP extensions and restart-register handling.
- Shared-library integration: `mips_linux_in_dynsym_stub` recognizes lazy-binding stubs either by `.MIPS.stubs` membership or instruction pattern; `mips_linux_svr4_solib_ops` extends Linux SVR4 solib ops to treat those stubs as resolver code; `mips_linux_skip_resolver` also special-cases `__dl_runtime_resolve`.
- Signal/syscall mapping: `mips_gdb_signal_to_target` and `mips_gdb_signal_from_target` reconcile Linux/MIPS nonstandard signal numbering, especially realtime ranges; `mips_linux_get_syscall_number` reads `$v0`; `mips_linux_syscall_next_pc` special-cases sigreturn syscalls.
- Dependencies: MIPS core arch helpers, Linux/glibc/SVR4 ABI hooks, target descriptions from generated `features/*.c`, regset interfaces, and tramp-frame/trad-frame unwinding infrastructure.
- Risks: many offsets encode historical kernel layouts and compatibility quirks; FP regset code assumes kernel `ptrace`/core layout conventions that changed repeatedly on MIPS I; resolver stub detection relies on fixed instruction sequences and may miss alternative linker output.
- Study notes: this is the main semantic hub for Linux/MIPS support. If investigating register corruption or unwind bugs, the regset pack/unpack functions and sigframe offset tables are the first places to compare against kernel ABI definitions.

## `sources/binutils-gdb/gdb/mips-linux-tdep.h`
- Purpose: shared Linux/MIPS ABI constants, typedefs, register-slot numbering, target-description externs, and prototypes for regset conversion helpers.
- Important symbols: `ELF_NGREG`/`ELF_NFPREG`, `mips_elf_*` and `mips64_elf_*` types model kernel ELF regsets; `FPR_BASE`, `PC`, `CAUSE`, `BADVADDR`, `DSP_CONTROL`, `EF_*`, and `MIPS64_EF_*` define ptrace/core indices; `MIPS_RESTART_REGNUM = 79` reserves the Linux syscall-restart pseudo-register slot.
- Integration role: consumed by both `mips-linux-tdep.c` and `mips-linux-nat.c` so live ptrace access and core-file decoding share the same numbering and structure sizes.
- Dependencies: target-description support via `gdbsupport/tdesc.h`; actual semantics depend on the implementation file and kernel ABI compatibility.
- Risks: comments say values are copied from kernel headers; if kernel-side definitions drift, both ptrace and core handling can silently diverge.
- Study notes: this header is the quickest map from GDB regnums to Linux/MIPS external ABI slots.

## `sources/binutils-gdb/gdb/mips-netbsd-nat.c`
- Purpose: NetBSD native ptrace backend for MIPS register fetch/store.
- Important symbols: `mips_nbsd_nat_target` overrides `fetch_registers` and `store_registers`; `getregs_supplies` defines which regnums are covered by `PT_GETREGS`.
- Integration role: uses NetBSD ptrace requests (`PT_GETREGS`, `PT_SETREGS`, `PT_GETFPREGS`, `PT_SETFPREGS`) and delegates layout translation to `mipsnbsd_supply_reg`, `mipsnbsd_fill_reg`, `mipsnbsd_supply_fpreg`, and `mipsnbsd_fill_fpreg` from `mips-netbsd-tdep.c`.
- Dependencies: `<machine/reg.h>` kernel structs, `nbsd_nat_target`, and MIPS register numbering helpers.
- Risks: no partial-write optimization beyond the `getregs_supplies` split; fetching/storing FP state is keyed off `regno >= fp0`, so any sparse or nonstandard FP numbering would matter.
- Study notes: this file is intentionally thin; nearly all ABI knowledge is pushed into the NetBSD tdep file.

## `sources/binutils-gdb/gdb/mips-netbsd-tdep.c`
- Purpose: NetBSD/MIPS ABI support for regsets/core notes, native register marshaling, longjmp target recovery, register accessibility policy, solib layout, and OS ABI initialization.
- Important symbols: `MIPSNBSD_NUM_GREGS`/`MIPSNBSD_NUM_FPREGS`; `mipsnbsd_supply_gregset` and `mipsnbsd_supply_fpregset` decode `.reg`/`.reg2`; `mipsnbsd_supply_reg`/`fill_reg` and `mipsnbsd_supply_fpreg`/`fill_fpreg` are used by native ptrace code.
- Register accessibility policy: `mipsnbsd_cannot_fetch_register` and `mipsnbsd_cannot_store_register` block `$zero` and `fp_implementation_revision`; native supply helpers honor these hooks by supplying `NULL` for unreadable registers.
- Longjmp/shared-library support: `mipsnbsd_get_longjmp_target` reads the saved PC from `jmp_buf` based on `mips_isa_regsize`; `mips_nbsd_ilp32_svr4_solib_ops` and `mips_nbsd_lp64_svr4_solib_ops` override `link_map` offsets for NetBSD/MIPS.
- Core-note behavior: `mipsnbsd_gregset` is marked `REGSET_VARIABLE_SIZE`, and `mipsnbsd_supply_gregset` can consume FP state appended after GPRs if the note is oversized.
- Dependencies: NetBSD generic ABI hooks, MIPS tdep APIs, regset/regcache infrastructure, and SVR4 solib support.
- Risks: the optional appended-FP-in-`.reg` behavior depends on note size and could hide malformed note layouts; the disabled `#if 0` sigtramp detector documents an approach that is not active, so signal unwinding support here is limited to what generic mechanisms provide.
- Study notes: compared with Linux/FreeBSD, NetBSD support is simpler and leans on shared register numbering matching the kernel ptrace structs.

## `sources/binutils-gdb/gdb/mips-netbsd-tdep.h`
- Purpose: declarations for NetBSD/MIPS native/core register marshaling helpers.
- Important symbols: `mipsnbsd_supply_reg`, `mipsnbsd_fill_reg`, `mipsnbsd_supply_fpreg`, `mipsnbsd_fill_fpreg`.
- Integration role: bridge between `mips-netbsd-nat.c` ptrace code and the ABI-aware register layout logic in `mips-netbsd-tdep.c`.
- Dependencies: opaque `regcache` types only; no layout constants are exposed here.
- Risks: callers must supply raw kernel buffer shapes correctly; header itself provides no guardrails.
- Study notes: very small surface area; almost all substantive behavior is in the `.c` file.

## `sources/binutils-gdb/gdb/mips-sde-tdep.c`
- Purpose: MIPS SDE-specific OSABI detection and frame unwinding for exception/signal trampoline frames.
- Important symbols: `mips_sde_frame_cache` reconstructs saved registers from an `xcptcontext` placed at an ABI-dependent offset from SP; `mips_sde_frame_unwind` and `mips_sde_frame_base` plug this into GDB’s unwinder/frame-base stacks; `mips_sde_elf_osabi_sniffer` identifies SDE binaries by `.sde*` sections when generic ELF OSABI sniffing is inconclusive.
- Unwinding model: recognizes only functions named `_xcptcall` or `_sigtramp`; maps CP0 status/cause/EPC/badvaddr, GPRs, and HI/LO from the saved exception frame; frame ID uses `(start_addr, stack_addr)`.
- ABI sensitivity: stack offset to `xcptcontext` differs for `MIPS_ABI_O32` vs `N32/N64`; comments note the N32/N64 path is effectively a “wild guess”.
- Dependencies: frame/unwind APIs, symbol lookup via `find_pc_partial_function`, ELF metadata via `elf-bfd.h`, and generic MIPS ABI helpers.
- Risks: sniffer is symbol-name based rather than instruction/layout based; the N32/N64 exception-frame offset guess is fragile; no FP/DSP state is restored here even though SDE may save more context.
- Study notes: this file is narrowly scoped and not a general OS ABI layer; it exists to make SDE exception frames unwindable once an SDE binary has been identified.
