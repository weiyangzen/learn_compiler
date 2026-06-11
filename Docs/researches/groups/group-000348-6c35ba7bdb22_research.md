## `sources/binutils-gdb/gdb/remote.h`
- Purpose: public interface for GDB remote-target packet transport and related helpers. It exposes the basic send/receive packet API, remote file-transfer entry points, notification plumbing, and a callback abstraction for packet tracing or transformation.
- Important symbols: `remote_debug` gates debug output; `remote_debug_printf*` and `REMOTE_SCOPED_DEBUG_ENTER_EXIT` standardize remote logging; `getpkt`/`putpkt` are the low-level packet I/O primitives; `send_remote_packet_callbacks` defines `sending`/`received` hooks around `send_remote_packet`; `remote_register_number_and_offset`, `remote_register_is_expedited`, and `register_remote_g_packet_guess` tie remote register layout to `gdbarch`/`target_desc`.
- Dependencies/configuration: depends on `remote-notif.h`, forward-declared `remote_target`, `process_stratum_target`, `target_desc`, and `gdbarch`. The callback API uses `gdb::array_view<const char>`, so callers work on transient packet buffers rather than owning strings.
- Integration role: this header is the contract between remote protocol implementation code and the rest of GDB. It connects packet transport, target-description registration, remote file operations, and non-stop notification handling.
- Risks/study notes: `send_remote_packet` explicitly rejects empty payloads and non-remote current targets; callback `received` buffers are not stable after return, so consumers must copy if needed; comments encode packet size assumptions around `putpkt` and debugging null termination, which are ABI-sensitive for packet formatting.

## `sources/binutils-gdb/gdb/reply_mig_hack.awk`
- Purpose: post-processes Mach Interface Generator reply-server output so reply handlers can accept “error-only” replies, matching MIG’s error-return behavior.
- Important symbols/flow: `parse_phase` drives a strict state machine over generated C; it records the first argument type/name (`arg_type_code_name[0]`, `arg_name[0]`), collects type-check structure names (`arg_check_name[]`), captures the user handler symbol (`user_function_name`), then injects an early-return block before MIG type-check code.
- Dependencies/configuration: depends entirely on exact textual patterns in MIG output such as `mig_internal void _X..._reply`, `typedef struct`, `} Request`, `mig_external kern_return_t`, and `#if TypeCheck`. It prints transformed C source directly.
- Integration role: build-time source-massaging step for generated reply server code; it is not general-purpose AWK, but a narrowly targeted compatibility shim for Mach/GDB reply handling.
- Risks/study notes: comments already flag extreme fragility. The script assumes struct layout, naming conventions, and that coercing `user_function_name` to a two-argument function pointer is acceptable. Any MIG output format change, union-heavy request structs, or different handler signatures can silently break the transform.

## `sources/binutils-gdb/gdb/reverse.c`
- Purpose: implements user-facing reverse execution commands and bookmark management for execution history.
- Important symbols: `exec_reverse_once` temporarily switches `execution_direction` to `EXEC_REVERSE` via `make_scoped_restore`, then reuses normal commands (`step`, `next`, `continue`, etc.); command wrappers are `reverse_step`, `reverse_next`, `reverse_stepi`, `reverse_nexti`, `reverse_continue`, `reverse_finish`. Bookmark state lives in `struct bookmark`, `all_bookmarks`, and `bookmark_count`.
- Dependencies/configuration: uses target capability checks (`target_can_execute_reverse`, `target_get_bookmark`, `target_goto_bookmark`), CLI registration helpers (`add_com`, `add_info`, `add_cmd`, aliases), register/frame helpers (`get_thread_regcache`, `regcache_read_pc`, `find_sal_for_pc`, `get_current_frame`), and parser helpers like `number_or_range_parser`.
- Integration role: bridges core infrun reverse-execution support into CLI commands; bookmark commands provide a target-backed opaque history marker plus local metadata (`pc`, `sal`, display number).
- Risks/study notes: bookmark persistence is entirely session-local except for target-supplied opaque IDs; quoted/special bookmark arguments bypass numeric lookup and are handed directly to the target; bookmark display prints `opaque_data` as a string, so the target-supplied bookmark identifier must be string-compatible for sane output.

## `sources/binutils-gdb/gdb/riscv-fbsd-nat.c`
- Purpose: native ptrace-backed register access layer for FreeBSD/RISC-V inferiors.
- Important symbols: `riscv_fbsd_nat_target` overrides `fetch_registers` and `store_registers`; general and FP register transfers delegate to templated `fetch_register_set`/`store_register_set` with `PT_GETREGS`/`PT_SETREGS` and `PT_GETFPREGS`/`PT_SETFPREGS`. `RISCV_ZERO_REGNUM` is always supplied as zero on fetch.
- Dependencies/configuration: depends on FreeBSD kernel interfaces from `<sys/ptrace.h>` and `<machine/reg.h>`, plus regset definitions exposed by `riscv-fbsd-tdep.h`.
- Integration role: installs a FreeBSD inferior child target in `INIT_GDB_FILE`, letting generic GDB register-cache logic talk to native FreeBSD RISC-V processes through architecture-specific regsets.
- Risks/study notes: zero register handling is asymmetric by design: it is synthesized on fetch and never meaningfully stored. Correctness depends on the FreeBSD `struct reg`/`struct fpreg` layouts matching the regset maps in the tdep file.

## `sources/binutils-gdb/gdb/riscv-fbsd-tdep.c`
- Purpose: FreeBSD-specific RISC-V ABI layer: regset/corefile layout, signal-trampoline unwinding, TLS lookup, shared-library setup, and OSABI registration.
- Important symbols/configuration: `riscv_fbsd_gregmap` and `riscv_fbsd_fpregmap` describe FreeBSD register ordering; exported `riscv_fbsd_gregset`/`riscv_fbsd_fpregset` back native/corefile access; `riscv_fbsd_iterate_over_regset_sections` emits `.reg` and `.reg2`; `riscv_fbsd_sigframe_init` reconstructs saved registers from `sigframe`/`ucontext` offsets and checks `_MC_FP_VALID`; `riscv_fbsd_get_thread_local_address` derives DTV address from `%tp`.
- Dependencies: relies on generic FreeBSD hooks (`fbsd_init_abi`, `fbsd_get_thread_local_address`), RISC-V helpers (`riscv_isa_xlen`, `riscv_supply_regset`, register numbers), trampoline infrastructure, SVR4 solib/TLS support, and raw target memory reads.
- Integration role: this is the main FreeBSD RISC-V architecture adapter registered via `gdbarch_register_osabi`; native code, corefiles, unwinding, TLS, and solib handling all route through it.
- Risks/study notes: several offsets are hard-coded (`RISCV_SIGFRAME_UCONTEXT_OFFSET`, `RISCV_UCONTEXT_MCONTEXT_OFFSET`), so kernel/libc layout drift would break unwinding. The trampoline matcher works around mixed 16/32-bit instructions by pretending instruction size is 16 bits and splitting 32-bit instructions into two slots; that is subtle and worth preserving carefully.

## `sources/binutils-gdb/gdb/riscv-fbsd-tdep.h`
- Purpose: small shared header for FreeBSD/RISC-V regset constants and extern regset objects.
- Important symbols/configuration: `RISCV_FBSD_NUM_GREGS` defines the GPR block as 31 X registers plus `EPC` and `SSTATUS`; `RISCV_FBSD_SIZEOF_FPREGSET` fixes FP core/native storage at 32 × 128-bit FP regs plus 64-bit `CSR_FCSR`, regardless of narrower ISA support; exports `riscv_fbsd_gregset` and `riscv_fbsd_fpregset`.
- Dependencies: includes `regset.h` only; consumers are the native and tdep implementations.
- Integration role: centralizes the FreeBSD register-set ABI so native ptrace code and corefile/tdep code stay in sync.
- Risks/study notes: the FP regset size is intentionally maximal even when only `F` or `D` is supported; any producer/consumer mismatch on this fixed-size assumption will corrupt FP register interpretation.

## `sources/binutils-gdb/gdb/riscv-linux-canonicalize-syscall-gen.c`
- Purpose: autogenerated syscall-number translation table from native RISC-V Linux syscall IDs to GDB’s canonical `gdb_syscall` enum for process-record support.
- Important symbols: single function `riscv_linux_canonicalize_syscall(int)` implemented as a large `switch`; unmapped or unsupported syscalls return `gdb_sys_no_syscall`. Commented-out `case` lines document known numbers that currently have no canonical mapping.
- Dependencies/configuration: includes `riscv-linux-tdep.h`; generation source is noted in the banner (`riscv-linux-canonicalize-syscall-gen.py`), so this file should not be hand-edited.
- Integration role: used by RISC-V Linux process-record code to normalize syscall semantics before dispatching to generic Linux recording logic.
- Risks/study notes: coverage gaps are explicit and operationally important, because unsupported syscalls degrade record/replay with warnings/failures upstream. Since it is generated, fixes belong in the generator or source tables, not here.

## `sources/binutils-gdb/gdb/riscv-linux-nat.c`
- Purpose: GNU/Linux native RISC-V target implementation for register access and target-description discovery.
- Important symbols: `riscv_linux_nat_target` overrides `fetch_registers`, `store_registers`, and `read_description`; `supply_gregset_regnum` / `fill_gregset` map Linux kernel GPR layout to GDB’s numbering (kernel stores PC in slot 0, GDB in `RISCV_PC_REGNUM`); `supply_fpregset_regnum` / `fill_fpregset` do the same for FP registers and `FCSR`; `read_description` calls `riscv_linux_read_features` then `riscv_lookup_target_description`.
- Dependencies/configuration: uses `ptrace(PTRACE_GETREGSET/SETREGSET)` with `NT_PRSTATUS` and `NT_FPREGSET`, `struct iovec`, Linux nat base classes, ELF greg/fpreg types, and `nat/riscv-linux-tdesc.h`. `NFPREG` is locally defined as a workaround for glibc header issues.
- Integration role: this is the live-process Linux backend underneath RISC-V GDB sessions; it fills the register cache and chooses an architecture description matching the inferior’s actual feature set.
- Risks/study notes: only integer regs, FP regs, and `MISA` are handled; `MISA` is currently faked as zero and other CSRs are intentionally unsupported for security reasons. FP transfer size depends on runtime `register_size`, so target description and kernel regset sizing must stay consistent.

## `sources/binutils-gdb/gdb/riscv-linux-tdep.c`
- Purpose: main GNU/Linux RISC-V ABI support layer covering regsets/corefiles, signal unwinding, TLS, syscall stepping, syscall recording, and `catch syscall` integration.
- Important symbols/configuration: `riscv_linux_gregmap`/`riscv_linux_fregmap` define corefile/native ordering; `riscv_linux_iterate_over_regset_sections` emits `.reg` and `.reg2`; `riscv_linux_sigframe` plus `riscv_linux_sigframe_init` recognize and unwind Linux `rt_sigframe`; `riscv_linux_syscall_next_pc` special-cases `rt_sigreturn`; `riscv_linux_syscall_record` canonicalizes syscalls then delegates to `record_linux_system_call`; `riscv_linux_record_tdep_init` fills a large `linux_record_tdep` size/ioctl/fcntl table for replay correctness; TLS helpers are `riscv_linux_get_tls_dtv_addr` and `riscv_linux_get_tls_dtp_offset`.
- Dependencies: tightly coupled to `riscv-tdep.h`, Linux ABI helpers, SVR4 TLS/solib code, `record-full.h`, `linux-record.h`, and the autogenerated syscall canonicalizer declaration. It also depends on runtime `riscv_gdbarch_tdep` feature info for FP presence and syscall behavior hooks.
- Integration role: registered as the RISC-V Linux OSABI initializer, this file wires architecture-specific behavior into generic GDB subsystems: stepping, unwinding, shared libraries, TLS, system-call catchpoints, and process record/replay.
- Risks/study notes: many structure sizes and ioctl constants are hard-coded for record/replay; any ABI drift here creates subtle replay corruption. TLS logic branches on musl vs glibc and uses raw pointer arithmetic off TP, so libc misclassification is fatal. Signal-frame offsets are fixed constants and depend on Linux/ucontext layout.

## `sources/binutils-gdb/gdb/riscv-linux-tdep.h`
- Purpose: declares the Linux RISC-V syscall canonicalization hook used by process-record code.
- Important symbols: `extern enum gdb_syscall riscv_linux_canonicalize_syscall (int syscall);`
- Dependencies/configuration: includes `linux-record.h` for `enum gdb_syscall`.
- Integration role: minimal interface boundary between the autogenerated syscall map and the hand-written Linux tdep implementation.
- Risks/study notes: intentionally narrow; any consumer expecting more Linux/RISC-V ABI declarations must include the `.c`’s broader dependencies directly.

## `sources/binutils-gdb/gdb/riscv-none-tdep.c`
- Purpose: bare-metal / `GDB_OSABI_NONE` RISC-V target support, mainly for regset/corefile handling outside Linux/FreeBSD.
- Important symbols/configuration: `riscv_gregmap` and `riscv_fregmap` mirror Linux-style corefile layout; `riscv_csrset` is mutable because CSR presence is driven by the current target description; `riscv_update_csrmap` rebuilds the CSR regmap dynamically from the `csr` feature’s register list; `riscv_iterate_over_regset_sections` emits `.reg`, optional `.reg2`, and optional `.reg-riscv-csr`.
- Dependencies: uses target descriptions (`gdbarch_target_desc`, `tdesc_find_feature`, `riscv_feature_name_csr`), user-register name lookup, regcache/regset utilities, and optional `elf_none_init_abi` behind `HAVE_ELF`.
- Integration role: provides a generic non-OS RISC-V ABI registration so bare-metal core dumps or targets with XML descriptions can preserve GPR/FPR/CSR state.
- Risks/study notes: CSR corefile layout is target-description-dependent, and the comment explicitly says the user must read the core with the same target description used to write it. `riscv_csrset.regmap` is global mutable state; repeated updates delete and recreate the map, so shared/global lifetime assumptions matter.

## `sources/binutils-gdb/gdb/riscv-ravenscar-thread.c`
- Purpose: supplies RISC-V register-save layout metadata for Ravenscar task/thread debugging.
- Important symbols/configuration: `LAST_REGISTER` limits the tracked register space to `RISCV_FIRST_FP_REGNUM + 14`; `riscv_ravenscar_ops` fills `reg_offsets[]` with save-area offsets for callee-saved integer registers (`RA`, `SP`, `S0`-`S11`, plus `PC` sharing offset 0) and FP saved registers `FS0`-`FS11`; unsaved/unavailable registers get `-1`. Offsets are scaled by `riscv_isa_xlen(arch)`.
- Dependencies: depends on `ravenscar_arch_ops` infrastructure plus RISC-V register numbering helpers.
- Integration role: `register_riscv_ravenscar_ops` installs an architecture-specific register-offset table into `gdbarch`, allowing Ravenscar support code to recover task contexts from saved register blocks.
- Risks/study notes: the mapping is selective, not complete; callers must tolerate `-1` for unsupported registers. `PC` and `RA` sharing offset 0 is a notable convention that should match the Ravenscar runtime’s context layout exactly.

## `sources/binutils-gdb/gdb/riscv-ravenscar-thread.h`
- Purpose: declaration header for installing RISC-V Ravenscar support into a `gdbarch`.
- Important symbols: `register_riscv_ravenscar_ops (struct gdbarch *gdbarch)`.
- Dependencies/configuration: only forward-declares `struct gdbarch`.
- Integration role: lets other RISC-V architecture setup code opt into Ravenscar thread-context handling without exposing implementation details.
- Risks/study notes: this header is intentionally tiny; all semantic detail lives in the `.c` file’s register-offset mapping.
