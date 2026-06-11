## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-loading-06.xml`
Purpose: minimal RISC-V target description used to test XML target-description loading for a 32-bit core plus 32-bit FPU registers. Key config is `architecture=riscv` with `org.gnu.gdb.riscv.cpu` and `org.gnu.gdb.riscv.fpu`; integration is via GDB tdesc parsing, and the main study point is register ordering/types because there are no CSR edge cases here.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-32.xml`
Purpose: richer 32-bit RISC-V tdesc that exercises register-name handling beyond plain loading. Important details are duplicated `fflags`/`frm`/`fcsr` across FPU and CSR features, an `unknown_csr`, and legacy `dscratch` that GDB must not rename; risk is name dedup/alias logic rather than XML syntax.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs-64.xml`
Purpose: 64-bit RISC-V tdesc variant for register-discovery tests on RV64. Key config adds 64-bit GPRs, a `union id="riscv_double"` for FPR typing, duplicated FP CSR registers, `unknown_csr`, and `dscratch`; integration role is validating RV64 register typing plus duplicate/unknown CSR behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-tdesc-regs.c`
Purpose: trivial inferior for the RISC-V tdesc register tests. It contributes only a `main` symbol so the test harness can launch a process while focusing entirely on remote/tdesc register metadata; there is no behavioral risk inside the C code.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.S`
Purpose: handcrafted RISC-V assembly to test prologue scanning when undecodable long instructions appear before the real prologue. Important config is `BAD_INSN_LEN` selecting a fake 6-byte or 8-byte opcode via `.byte`, pointer-size-dependent `sd/sw` and `ld/lw`, and exported `bar`/`func`; risk is entirely in unwinder robustness, not execution, because the fake instruction is skipped by `tail 1f`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.c`
Purpose: C driver that calls the assembly `bar` and `func` entry points. Integration role is to create a normal executable around the assembly prologue test; study note is that behavior is intentionally simple so any failure should point at unwind/prologue decoding.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li-foo.s`
Purpose: RV64 assembly function whose prologue includes compressed immediate instructions before saving `ra`/`fp`. Important symbols are `foo` and the `call bar@plt`; the core risk under test is whether GDB’s prologue unwinder recognizes `c.li` and `c.lui` as non-frame-setup instructions instead of getting confused before the save slots are established.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li.c`
Purpose: C harness for the `foo` assembly routine and local `bar`. Integration is just `main -> foo -> bar`; study note is the comment references `-asm.s` while the visible assembly file is `-foo.s`, so filenames drift slightly even though the linkage intent is clear.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-ld-lw-foo.s`
Purpose: RV64 prologue-scanning testcase modeling stack-canary loads before `ra` is saved. Key instructions are `lla`, `lw`, `ld`, `c.lw`, `c.ld`, then `sd ra,16(sp)` and `sd s0,8(sp)`; integration role is reproducing a glibc-like prologue pattern that can break naive unwinders.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-ld-lw.c`
Purpose: simple C entry point for the canary-load assembly testcase. Dependencies are `foo` from assembly and local `bar`; study note is the comment names `riscv64-unwind-prologue-with-ld-foo.s`, which appears slightly stale relative to the visible file name.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.c`
Purpose: harness for an RV64 testcase where the prologue uses `c.mv`. Integration is `main -> foo`, with `bar` supplied by assembly; the C side is intentionally inert so failures isolate compressed-move prologue handling.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.s`
Purpose: assembly testcase verifying unwinder understanding of `c.mv` in the prologue. Important symbols are leaf `bar` and `foo`, where `foo` copies `ra` into `t3`, saves `t3`, restores it, and moves back to `ra`; risk is that unwind logic may miss the nonstandard temporary register route for the return address.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-multiarch.c`
Purpose: standalone ELF/core-note rewriting utility for s390 multiarch tests, not an inferior program. Important symbols are `struct elfbuf`, `ELFBUF_*` macros, `elfbuf_handle_auxv`, `elfbuf_handle_note_segment`, and `elfbuf_handle_core_notes`; integration role is producing mutated core files by masking HWCAP and corrupting selected note types, with risks around unchecked `malloc/realloc/fread/fwrite` results and host-endianness assumptions while manually casting raw ELF buffers.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-stackless.S`
Purpose: s390 assembly that deliberately uses an invalid stack pointer and link register to test stackless/unwinder behavior. Key behavior is `la %r15,3(0,0)`, `la %r14,1(0,0)`, then executing code outside any function before `st %r15,0(%r15)` and `br %r14`; this is designed to stress frame discovery, not to be a valid program.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-tdbregs.c`
Purpose: exercise s390 transactional-execution debug register handling. Important symbols are `my_tbegin`, `my_tend`, `try_transaction`, and `crash_in_transaction`; the inline raw opcodes avoid toolchain dependency on mnemonic support, and the main risk/study point is that the test intentionally faults inside a transaction.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-vregs.S`
Purpose: s390 vector-register test program that checks availability, stores VRs, mutates them, and provides breakpoint “pit stops.” Important routines are `check_vx`, `store_vrs`, `change_vrs`, and `main`, plus `save_area`; integration role is validating GDB register fetch/display across vector state transitions, with raw `.byte`/`.insn` use chosen to control exact opcodes.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/skip-prologue.c`
Purpose: C-only skip-prologue testcase with marker labels emitted via inline asm. Important symbols are `f1_prologue_end` through `f4_prologue_end`; integration role is giving the test harness explicit ground truth for where GDB should consider each prologue finished, including call-through wrappers.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc-sysstep.c`
Purpose: SPARC testcase for single-stepping through system-call/signal boundaries. Important dependencies are `signal`, `kill`, `getpid`, and `SIGALRM`; study note is that the actual debug interest is around the signal delivery/return path, not the trivial C logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc64-adi.c`
Purpose: sparc64 Application Data Integrity testcase that sets ADI tags on shared memory, mmap memory, and heap memory, then triggers a version-mismatch trap. Important dependencies are many Solaris/SPARC APIs plus `adi.h`, `mprotect(..., PROT_ADI)`, `adi_set_version`, and `adi_clr_version`; risks include visible likely copy/paste issues where `mprotect` uses `shmaddr` instead of `maddr`/`haddr`, but for study the key point is that the final unversioned store is intentionally faulting.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/sparc64-regs.S`
Purpose: KAT-style sparc64 assembly for decoding condition-code and floating-status registers. `test_ccr` writes many bit patterns to `%ccr`, `test_fsr` stages successive values through memory into `%fsr`, and `main` calls both; integration role is to give GDB deterministic register states at known comments/breakpoints.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-bx-pc.S`
Purpose: ARM/Thumb testcase for PC adjustment when executing `bx pc` from Thumb mode. Important config is `.thumb` entry followed by `.code 32` after `bx pc`; the study point is interworking state/PC correction, not function logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-prologue.c`
Purpose: large ARM Thumb prologue/unwinder testcase encoded mostly as inline assembly blocks. Important routines are `tpcs_frame`, `tpcs_frame_1`, `switch_stack_to_same`, `switch_stack_to_other`, and `write_sp`; integration role is stressing frame analysis with `-mtpcs-frame`-style FP use, explicit saved-register shuffling, and direct `sp` writes.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-singlestep.S`
Purpose: Thumb single-step testcase with a deliberately missing `.thumb_func` on `foo` to create an incorrect execution-mode transition scenario. `main` calls `foo` via `blx`; the risk under study is GDB’s state tracking across bad symbol-mode metadata.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb2-it.S`
Purpose: comprehensive Thumb-2 IT-block test corpus. Important content is the `__thumb2__` guard and functions `it_1` through `it_8` plus `it_breakpoints`, covering executed/skipped paths, flag changes, branches inside IT blocks, mixed instruction sizes, and false positives from instruction halves/data; integration role is validating disassembly, stepping, and breakpoint placement around IT state.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/vsx-regs.c`
Purpose: PowerPC VSX/Altivec inferior that populates vector registers and performs operations across function calls. Important symbols are `vector_fun` and vector locals `x`, `y`, `z`; study note is the explicit “next over” line meant to let GDB refetch registers before later vector-mutating instructions.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/vsx-vsr-float28.c`
Purpose: minimal testcase for `__float128` values in VSX/VSR register handling. It only multiplies two `__float128` locals; integration role is to force DWARF/type/register exposure for 128-bit FP without extra noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-avx512bf16.c`
Purpose: x86 AVX-512 BF16 register testcase that loads known float patterns into XMM/YMM/ZMM registers and converts them with `vcvtne2ps2bf16`. Important symbols are the `xmm_data`/`ymm_data`/`zmm_data` tables and the `move_*`/`convert_*` helpers; integration role is precise register-state generation at three `nop` breakpoints, with hard dependency on assembler/CPU support for BF16 mnemonics.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-avx512fp16-abi.c`
Purpose: ABI testcase for `_Float16` and `_Float16 _Complex` parameter/return handling. `square` and `plus` provide scalar and complex cases, and `main` forces both call sites; study note is that GDB is expected to understand calling convention and value printing, not merely register contents.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-avx512fp16.c`
Purpose: AVX-512 FP16 register testcase parallel to the BF16 file but using `vcvtps2phx` conversions. Important helpers move known float data into vector registers and convert XMM/YMM/ZMM widths, then stop at `nop`s; risk is heavy dependence on FP16 instruction support and exact register-width expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-set-solib-absolute-prefix.c`
Purpose: tiny inferior for shared-library path/prefix tests. It increments `global_var` twice and calls `abort()`, giving the harness a stable main executable with an obvious stop/crash point.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/aarch64.inc`
Purpose: AArch64 macro layer for architecture-neutral assembly tests. Important macros are `gdbasm_enter`, `gdbasm_leave`, `gdbasm_call`, `gdbasm_exit0`, and `gdbasm_startup`; integration role is encoding a simple frame convention and Linux `exit` syscall (`x8=93`) for `asmsrc*.s`.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/alpha.inc`
Purpose: Alpha-specific macro backend for the generic assembly-source tests. Key details are `.ent/.end`, GP setup via `ldgp`, frame metadata directives, and a local-only `jsr`-based `gdbasm_call`; study note is that unwind/debug metadata is as important here as the instructions themselves.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/arm.inc`
Purpose: ARM macro backend defining a classic APCS-style frame setup with `stmdb sp!, {fp, ip, lr, pc}`. Integration role is feeding machine-independent assembly tests; risk/study is that the macros encode debugger-visible prologue/epilogue patterns rather than optimal codegen.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/asmsrc1.s`
Purpose: primary source file for assembly-source debugging tests. It includes `common.inc` and `arch.inc`, defines `_start`, `main`, `foo3`, `exit`, a static function, and data vars with many “mark:” comments that the `.exp` side matches; risk is line-number sensitivity, explicitly warned in comments.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/asmsrc2.s`
Purpose: companion assembly file providing `foo2` for cross-file stepping/source lookup. It depends on the same macro layer as `asmsrc1.s`; integration role is testing file/line transitions and call chains across translation units.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/bfin.inc`
Purpose: Blackfin macro backend for generic assembly tests. Important macros wrap `LINK/UNLINK/RTS`, a software exception for exit, and an object-definition override with size/type metadata.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/common.inc`
Purpose: shared macro definitions and documentation for the `gdb.asm` tests. Important symbols are generic defaults for `gdbasm_datavar`, `gdbasm_declare`, `gdbasm_end`, and the empty `comment` macro; integration role is establishing the contract that each `arch.inc` must satisfy.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/empty.inc`
Purpose: placeholder include that expands only a comment macro. Integration role is likely to satisfy include structure on targets needing a no-op architecture fragment.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/frv.inc`
Purpose: FR-V macro backend encoding frame setup, LR save/restore, startup GP/SP initialization, and a halt-like exit. Study note is the startup sequence computes global-pointer-relative addresses explicitly, so debugger tests can run without CRT.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/h8300.inc`
Purpose: H8/300 macro backend for generic assembly tests. Key config includes manual stack/data init in `gdbasm_startup` and a `sleep`-based halt sequence for exit; integration role is to make the tests self-hosted on bare-like environments.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/i386.inc`
Purpose: i386 macro backend with classic `%ebp` frame setup and `hlt` exit. It is intentionally minimal so `asmsrc*.s` can test source/stepping rather than libc startup.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/ia64.inc`
Purpose: IA-64 macro backend using `alloc`, `ar.pfs`, and `b0` preservation. Integration role is to give the generic assembly tests a debuggable IA-64 calling pattern with explicit bundle-friendly `nop`s.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/iq2000.inc`
Purpose: IQ2000 macro backend for prologue/epilogue/call/startup/exit patterns. The main study point is that it encodes a tiny syscall-based exit and synthetic stack setup for standalone tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m32c.inc`
Purpose: M32C macro backend using `enter/exitd`, `jsr.a`, and memory-mapped exit signaling. Integration role is straightforward ABI abstraction for the generic assembly-source tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m32r-linux.inc`
Purpose: Linux-flavored M32R macro backend. Important details are delayed-slot style `->` compound syntax and `trap #0` exit; study note is that startup is lighter than bare-metal `m32r.inc` because Linux provides the stack.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m32r.inc`
Purpose: bare-metal M32R macro backend. It differs from `m32r-linux.inc` by explicitly synthesizing the stack from `_stack`; integration role is target-environment abstraction, not functional logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m68hc11.inc`
Purpose: M68HC11 macro backend with custom frame tracking via `_.frame` and ROM-to-RAM data copy in startup. This file is more stateful than most `arch.inc` files because the target environment needs explicit runtime-data initialization for debugger-visible globals.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/m68k.inc`
Purpose: m68k macro backend with `link/unlk` frames and `illegal` exit. Integration role is simple ABI normalization for the generic assembly stepping/source tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/mips.inc`
Purpose: MIPS macro backend with `.ent/.end`, `.frame`, `.mask`, PIC `cpload/cprestore`, and delayed-branch-aware epilogue. Study note is that this file matters for unwind metadata and branch-delay semantics as much as for instruction selection.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/netbsd.inc`
Purpose: emits a `.note.netbsd.ident` note section for binaries that need NetBSD branding. Integration role is ABI/tooling metadata rather than code execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/openbsd.inc`
Purpose: emits a `.note.openbsd.ident` note section for OpenBSD-branded test binaries. It is pure object-format metadata used by build/runtime tooling.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/pa.inc`
Purpose: HPPA 32-bit macro backend implementing a standard register-window-like frame pattern. Integration role is to hide architecture-specific call/return and data directives from the shared assembly tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/pa64.inc`
Purpose: HPPA 64-bit macro backend, parallel to `pa.inc` but using 64-bit loads/stores and wider frame movement. The main study point is debugger-visible frame layout rather than runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc.inc`
Purpose: PowerPC 32-bit macro backend with LR save/restore, stack update, and `sc` exit. Integration role is generic assembly-test support with conventional debuggable frames.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64.inc`
Purpose: PowerPC64 big-endian/ELFv1-style macro backend. Important detail is `gdbasm_declare` emitting entries in `.opd` plus a text symbol body; this is ABI-relevant binary tooling, not just syntax sugar.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/powerpc64le.inc`
Purpose: PowerPC64LE/ELFv2 macro backend. It drops `.opd`, sets `.abiversion 2`, and uses a simpler direct-function-symbol model; study note is that this file captures ABI differences GDB must respect when resolving code/data.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/s390.inc`
Purpose: s390 macro backend with explicit standard stack frame construction, callee-save handling, and an indirect-address-loading call helper. Integration role is to create predictable frames for the generic assembly tests on 31-bit s390.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/s390x.inc`
Purpose: s390x backend mirroring `s390.inc` but with 64-bit registers, frame sizes, and `brasl` direct calls. This file is debugger-relevant because frame slot offsets differ materially from 31-bit s390.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/sh.inc`
Purpose: SuperH macro backend with alignment-sensitive sequences and a conditional stack initialization path. Important study note is the warning that inserted `nop`s preserve alignment, so this backend is brittle by design for source/stepping correctness.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/sparc.inc`
Purpose: SPARC 32-bit macro backend using `save/restore`. Integration role is the usual abstraction layer, with exit deliberately implemented as a faulting load rather than an OS syscall.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/sparc64.inc`
Purpose: SPARC64 backend using a 64-bit `save` frame and `return %i7 + 8`. The main debugger-facing detail is the 64-bit return path and faulting `ldx`-based exit.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/v850.inc`
Purpose: V850 backend with manual callee-save register slots and `halt` exit. Integration role is conventional architecture adaptation for the shared assembly-source tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/x86_64.inc`
Purpose: x86-64 macro backend with `%rbp` frames and `hlt` exit. It is the simplest possible ABI adapter for the generic assembly stepping/source fixtures.

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/xstormy16.inc`
Purpose: xstormy16 macro backend defining basic call/frame/startup sequences. Study note is that `gdbasm_several_nops` is implemented as zero-effect `add` instructions, which matters if the target lacks a canonical `nop`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/access-mem-running.c`
Purpose: inferior for testing memory access while the process keeps running. Important symbols are `global_counter`, `global_var`, and `maybe_stop_here`; integration role is producing a slowly changing value with predictable timing via `usleep(5000)`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/add-symbol-file-attach.c`
Purpose: attach target that simply pauses forever with a known global `foo = 42`. Integration role is to let GDB attach to a live process and experiment with symbol-file operations without extra behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/advance-until-multiple-locations.cc`
Purpose: C++ testcase for `advance`/`until` behavior with inline functions and overloaded symbols. Important symbols are always-inlined `inline_func`, overloaded `ovld_func`, and `test`; risk under study is ambiguous/multi-location line tables rather than computation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/advance.c`
Purpose: classic stepping/advance fixture with several small functions and comment-marked lines. Important symbols are `foo`, `bar`, `func`, `func2`, `func3`, and `marker1`; integration role is providing predictable frame exits/calls for `advance` command semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/all-types.c`
Purpose: basic-type symbol/value fixture defining globals for core C scalar types. `dummy()` assigns each variable to prevent linker garbage removal; integration role is type-printing and symbol-lookup coverage, with minimal runtime logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/annota-input-while-running.c`
Purpose: simple inferior that sleeps for 5 seconds so annotation/input handling can be tested while the program runs. The only debugger-relevant point is the `return 0; /* set break here */` anchor.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/annota1.c`
Purpose: annotation-mode fixture with globals, a local array, signal-handler setup, prints, and a small increment loop. Integration role is to expose varied annotated events such as line stops, locals, and signal-related state.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/annota3.c`
Purpose: effectively the same fixture as `annota1.c`, likely used by a different annotation-path test. Study note is that duplication is intentional test data stability, not abstraction.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/anon.c`
Purpose: testcase for anonymous unions/bitfields nested inside a struct member. Important type is `struct outer`; integration role is to let GDB resolve anonymous field access like `val.data.six` after `memset` initialization.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/args.c`
Purpose: minimal argv/argc fixture that prints argument count and contents. Integration role is command-line argument propagation testing, with the final return line serving as a stable breakpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/argv0-symlink.c`
Purpose: empty main used for `argv[0]`/symlink-related startup tests. There is no internal behavior; all interesting semantics live in how the executable is invoked.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/array-repeat.c`
Purpose: array pretty-print/repetition fixture populating 1D/2D/3D arrays with mostly uniform values and boundary `9`s. Study note is that the data layout is crafted so GDB output compression should show repeated runs and obvious last-row/last-column exceptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/arrayidx.c`
Purpose: tiny global-array fixture for index and assignment tests. It only mutates `array[0]`, so GDB can verify symbol resolution and post-write inspection.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/asmlabel.c`
Purpose: test breakpointing on assembler labels embedded inside C functions. Important symbols are inline labels `L0`, `L1`, and `L2`; risk under study is mapping source-level breakpoints to assembler-only label locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/async-shell.c`
Purpose: long-sleeping inferior for asynchronous shell-command interaction tests. Integration role is simply to remain running for enough time that GDB can issue async commands.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/async.c`
Purpose: small call/return and line-control fixture for async execution tests. Important symbols are `foo`, `baz`, and `main`; the comment markers identify jump/until targets for the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-deleted-exec.c`
Purpose: attach testcase for a process whose executable may be deleted after startup. It sets `alarm(60)` and loops with `usleep`, making a durable attach target with little internal state.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-fail-twice.c`
Purpose: slow sleeper used when testing repeated failed attach attempts. The loop of 60 one-second sleeps gives a predictable process lifetime without signal or I/O noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-non-pgrp-leader.c`
Purpose: attach fixture involving a forked child so GDB can work with a non-process-group leader scenario. Important symbols are global `child_pid` and `marker`; integration role is exposing the child PID to the harness and keeping both processes alive in a loop.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-pie-misread.c`
Purpose: dual-purpose PIE attach fixture and source-generated stub container. Important config is `const char stub[]` filled via `#include GEN` when built for generation, and runtime behavior prints “sleeping” then sleeps; study note is that the generator path exists solely to synthesize a large data blob for attach/addressing tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-pie-noexec.c`
Purpose: long-sleeping PIE attach target for cases where the executable may be unavailable. The code is intentionally trivial so all failures point at attach/symbol resolution, not inferior behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-twice.c`
Purpose: stress attach semantics by having a child `ptrace(PTRACE_ATTACH)` its parent while the harness may also attach. Important dependencies are platform-specific `ptrace` variants and the fallback `sleep(600)`; risk is OS-specific ptrace behavior, which is exactly what the test wants.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach-wait-input.c`
Purpose: attach target that exposes its PID and loops until `should_exit` changes. Important symbols are `should_exit`, `mypid`, and `setup_done`; integration role is giving GDB a known synchronization point before entering the sleep loop.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach.c`
Purpose: classic attach target that spins until GDB writes `should_exit`. Important dependencies are `gdb_watchdog(60)` and globals `bidule`/`should_exit`; study note is that the busy loop intentionally maximizes attach responsiveness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach2.c`
Purpose: attach target variant that sleeps first to trigger system-call/register-fetch edge cases. It differs from `attach.c` by using `float bidule` and a shorter initial `sleep(10)`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/attach3.c`
Purpose: same family as `attach2.c`, but with `double bidule` and a longer `sleep(60)`. Integration role is covering type variation and longer syscall-stop behavior during attach.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/auto-connect-native-target.c`
Purpose: empty inferior for native-target auto-connect tests. There is no behavioral content; only startup/connection semantics matter.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/auto-load.c`
Purpose: trivial binary used to test auto-load logic without unrelated program behavior. It gives GDB a clean executable/object-file anchor.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/auxv.c`
Purpose: core-dump generator used for auxv/corefile inspection tests. Important symbols are globals in data/BSS/RO sections, `func1`, `func2`, and `ABORT`; integration role is producing a controlled crash with visible stack/data state, and `USE_RLIMIT` optionally forces unlimited core size.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/average.c`
Purpose: simple buggy average calculator used for debugging demonstrations. Important symbol is external `sum`, and the visible bug is `num_elements = high - low` instead of inclusive length; study note is that this makes it a good stepping/inspection target.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace-through-cu-nodebug-caller.c`
Purpose: caller-side translation unit for backtrace-across-nodebug-CU tests. `caller` uses a volatile local and subtracts `one` from the callback result to avoid tail-call optimization and to keep a real frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace-through-cu-nodebug-main.c`
Purpose: main-side translation unit that defines `callback` and calls external `caller`. Integration role is combining with the other CU to test backtracing through one CU that may lack debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/backtrace.c`
Purpose: straightforward backtrace fixture with `main -> foo -> bar -> baz`. Important config is `noinline` plus `ATTRIBUTE_NOCLONE` on each function to preserve the frame chain for GDB.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.c`
Purpose: frame-selection testcase with a simple nested call chain and a by-value struct parameter. `func_a` receives `struct foo obj`, then the chain descends to `func_d`; integration role is to let GDB inspect frames/arguments while the companion Python pretty-printer may invalidate cached frames.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bad-frame-selection.py`
Purpose: GDB Python pretty-printer extension that can deliberately invalidate the frame cache during printing. Important symbols are global `invalidate`, `FooPrinter.to_string`, and `gdb.invalidate_cached_frames()`; the key risk under study is GDB reentrancy and frame-cache consistency.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bar.c`
Purpose: tiny helper object providing `bar(int)` and static `barx`. Integration role is supplying a second compilation unit for tests that care about function lookup, symbol separation, or linked multi-file programs.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/basic-edit-cmd.c`
Purpose: simple source file with spaced-out executable lines for testing GDB’s `edit` command and location targeting. Important symbol is `global_var`; the filler comments intentionally separate executable locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/batch-preserve-term-settings.c`
Purpose: empty main for testing terminal-setting preservation in batch mode. No internal code paths matter beyond process startup and normal exit.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/baz.c`
Purpose: mirror of `bar.c` providing `baz(int)` and static `bazx`. Integration role is the same: lightweight extra CU and symbol for breakpoint/lookup tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bfd-errors-lib.c`
Purpose: simple shared-library source exposing `foo1`..`foo4` that print identifiable strings. Integration role is exercising BFD/shared-library error handling while keeping library code trivial.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bfp-test.c`
Purpose: binary floating-point fixture with `float`, `double`, and `long double` globals. The runtime just assigns representative values, making it useful for type/value inspection tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bg-exec-sigint-bp-cond.c`
Purpose: background execution testcase with repeated calls to `foo` inside a loop. Important symbols are `global`, `foo`, and loop index `i`; integration role is to give GDB many breakpoint hits while handling background SIGINT and conditions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bg-execution-repeat.c`
Purpose: background execution repeat testcase that hits `foo`, waits on a volatile flag, then hits `foo` again. Important symbol is `do_wait`; study note is that the wait loop is deliberately externally controllable by the debugger/harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bigcore.c`
Purpose: intentionally huge-memory core-dump generator for large-corefile handling tests. Important symbols include the custom print helpers, `maximize_rlimit`, the intrusive linked-list `struct list`, `bytes_allocated`, and the final null write; risks are deliberate resource abuse and faulting, with strong ABI/tooling relevance around large files, `off64_t`, and RLIMIT manipulation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bitfields.c`
Purpose: comprehensive signed/unsigned bitfield test over small integer storage. Important types are `struct fields`, nested `internalvartest`, and `container`; integration role is giving GDB many controlled states at `break1`..`break5`, with sign-extension behavior explicitly probed through global `i`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bitfields2.c`
Purpose: bitfield testcase for large `long long`-based fields. Important type is `struct fields` with 15/33/16-bit signed and unsigned members; study note is the file intentionally requires `long long` support and uses `tester()` repeatedly to give stable breakpoint opportunities.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-continue-ctrl-c.c`
Purpose: infinite-loop inferior for breakpoint-command scripts that continue execution until interrupted. `foo` just `usleep`s briefly, giving a tight but stoppable loop; the harness is expected to inject Ctrl-C behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-execution-x-script.c`
Purpose: small looped increment program used to test breakpoint commands invoked from sourced scripts. Important symbol is `increment`; integration role is stable repeated call behavior rather than algorithmic complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-run-with-ex.c`
Purpose: empty main used to test breakpoint commands together with `run` and `-ex`. No internal behavior is relevant.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cmds-sourced-script.c`
Purpose: same style as the previous file but for sourced-script handling. It exists purely as a clean inferior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-cond-failure.c`
Purpose: C++ breakpoint-condition testcase involving overloaded `foo(int)` and `foo(char)`. Important details are the multi-location breakpoint on the overloaded `foo(char)` definition and the single-location breakpoint inside `bar`; study note is that condition parsing/evaluation must distinguish location sets correctly.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-disabled-by-cond-lib.c`
Purpose: tiny shared library exposing `lib_global` and `lib_func`. Integration role is supporting the main executable’s test of conditionally disabled breakpoints across solib load/unload.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-disabled-by-cond.c`
Purpose: main program for conditional-breakpoint disabling tests around dynamic library loading. Important dependencies are `dlopen/dlsym/dlclose`, `SHLIB_NAME`, and `breakpt`; study note is that the three `breakpt()` calls give distinct phases before, during, and after the library’s lifetime.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-disabled-by-cond.py`
Purpose: GDB Python hook that records `breakpoint_modified` events. Important symbol is `bp_modified_list`; integration role is observing whether GDB toggles breakpoint state as conditions change.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bp-permanent.c`
Purpose: permanent-breakpoint testcase that copies instruction bytes around a chosen NOP slot and exercises normal hits, disabled hits, `next`, and signal cases. Important globals are `buffer`, `addr_bp`, `addr_after_bp`, and `counter`; study note is the `NOP` macro is target-specific so breakpoint-size assumptions remain valid.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/branch-to-self.c`
Purpose: inferior that may compile to a self-branching infinite loop, with an alarm handler that mutates `counter`. Integration role is testing whether GDB can manage stop/step behavior when the PC may not advance in the conventional way.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-always.c`
Purpose: very small call chain for basic breakpoint persistence tests. `main -> foo -> bar`, with the interesting breakpoint comment on `bar`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-caller-line.c`
Purpose: caller-line breakpoint fixture where `main` calls `callee` once. The code is intentionally minimal so GDB’s choice of caller vs callee line is easy to judge.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-dbg.cc`
Purpose: small C++ program for break/debug-info tests. Important symbols are `global_var`, `foo`, and `main`; runtime behavior is trivial so symbol and breakpoint resolution dominate.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-fun-addr1.c`
Purpose: placeholder executable for function-address breakpoint tests. No interesting runtime logic exists; it just gives a second CU/build artifact.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-fun-addr2.c`
Purpose: companion file defining `compute_something(int)` so the harness can test breaking by function address/name. `main` calls it once, providing a concrete code location.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-idempotent.c`
Purpose: repeated-call workload for verifying breakpoint insertion/removal idempotence under heavy reuse. Important symbols are `global`, `cond_global`, `foo`, `bar`, and `test`; the `for` loop runs `test()` 1000 times to make races or duplicate state visible.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-include.c`
Purpose: breakpoint-on-function-line testcase where the first executable statement comes from an included file. Important symbol is `next(int)` with `#include "break-include.inc"` at the start of the body; the key study point is that GDB should skip the prologue and report the include-file line, not the function declaration line.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-include.inc`
Purpose: included fragment supplying the first real statement of `next`. Its single line `i = i + 1;` is the intended resolved breakpoint location.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-inline.c`
Purpose: inline-function breakpoint testcase. Important symbols are static `g` and inline `foo`; integration role is checking whether GDB can place/resolve breakpoints on inlined code.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-interp-lib.c`
Purpose: shared library that either raises `SIGSEGV` or prints “sleeping” and sleeps based on a string argument. Important symbols are `libfunc`, `v`, and `vptr`; integration role is exercising interpreter/shared-library breakpointing across crash and long-running cases, with `vptr` present to force a relocation pattern on i386.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-interp-main.c`
Purpose: main executable for the previous shared-library test. It asserts `argc == 2` and forwards `argv[1]` to `libfunc`, making library behavior externally selectable.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-main-file-remove-fail.c`
Purpose: fixture for testing behavior when main executable mappings/files disappear. Important symbols are `pg_size`, `start`, and `foo`; `munmap(0, 0)` is present mainly as a compile-time feature probe for `munmap`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-on-linker-gcd-function.cc`
Purpose: testcase for setting a breakpoint on a function likely removed by linker garbage collection. `foo()` is unreferenced except for its comment marker; integration role is verifying GDB behavior when debug info names a function that may not survive linking.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-probes-solib.c`
Purpose: tiny shared library exposing `foo(int)` for probe-related breakpoint tests. The implementation is simple arithmetic; all interesting behavior is in how the solib is loaded/probed.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-probes.c`
Purpose: main program that `dlopen`s and `dlclose`s a shared library named by `SHLIB_NAME`. Integration role is shared-library probe/breakpoint lifecycle testing, with assertions ensuring the load succeeds.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break-unload-file.c`
Purpose: simple executable with `foo` and `bar` to test breakpoints as code/files are unloaded or removed from symbol consideration. Runtime behavior is linear and intentionally boring.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break.c`
Purpose: classic multi-purpose breakpoint testcase with recursion, multiline conditions, helper calls, and many comment-marked source locations. Important symbols are `factorial`, `multi_line_if_conditional`, `multi_line_while_conditional`, `marker1`..`marker4`, and `need_malloc`; integration role is broad breakpoint-placement coverage across lines, calls, recursion, and statement boundaries.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/break1.c`
Purpose: companion CU for `break.c`, mostly supplying one-line marker functions and tag-completion data types. Important symbols are `struct some_struct`, `enum some_enum`, `union some_union`, `values`, and `marker1`..`marker4`; study note is that these symbols support both breakpoint tests and completion/tag-resolution tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/breakpoint-in-ro-region.c`
Purpose: executable with many identical assignments to `i` so breakpoints can be moved into read-only-mapped code regions and still be reasoned about line by line. The repeated stores provide many nearby candidate locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/breakpoint-shadow.c`
Purpose: two-line volatile assignment fixture for testing overlapping/shadowed breakpoint behavior. Important markers are `break-first` and `break-second`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bt-on-fatal-signal.c`
Purpose: minimal executable for backtrace-on-fatal-signal scenarios. The file itself does nothing special; the fatal-signal condition is expected to be induced externally.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/bt-selected-frame.c`
Purpose: backtrace formatting/selected-frame testcase with `main -> func -> breakpt`. `breakpt` uses an empty asm memory clobber to discourage optimization away of the frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/build-id-seqno.c`
Purpose: empty main used for build-id/sequence-number tests. The interesting behavior is in build metadata, not source logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/c-linkage-name-2.c`
Purpose: testcase for C symbols with explicit assembly linkage names that resemble C++ mangling. Important symbol is global `mundane asm ("symada__cS")`, plus `do_something` and `do_something_other_cu`; integration role is checking that GDB treats `DW_AT_linkage_name` correctly without inappropriate demangling.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/c-linkage-name.c`
Purpose: driver CU for the custom-linkage-name test. It simply calls `do_something_other_cu`, keeping the linkage-name complexity isolated in the other file.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/cached-source-file.c`
Purpose: source-cache regression testcase for symbol reloads. `foo` prints `"hello\n"` and `main` calls it; the real value is stable source text and line numbers, which comments warn the `.exp` depends on.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-ar-st.c`
Purpose: extensive inferior-call ABI testcase emphasizing argument passing for enums, arrays, many small/large structs, and long argument lists. Important content is the large family of `init_*`, `print_*`, and `sum_*` functions plus numerous tagged breakpoint comments; risks/study points are ABI-sensitive struct passing/return conventions and the fact that the program is intentionally verbose to expose many debugger-invoked call shapes.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-rt-st.c`
Purpose: complementary inferior-call ABI testcase focused on functions returning structs of many sizes. Important pieces are the returned-struct `print_*` functions, `init_*` helpers, and `loop_count`; integration role is validating how GDB materializes returned aggregates in registers or memory depending on ABI.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-sc.c`
Purpose: generic scalar-call testcase parameterized by typedef `T`, allowing many build variants for different scalar return/argument types. Important symbols are globals `foo`, `L`, `init`, and functions `fun`, `Fun`, and `zed`; the infinite loop repeatedly calls `fun` so `advance fun` always occurs after state reset.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-signals.c`
Purpose: inferior-function-call testcase in the presence of signals. Important symbols are `handle_signal`, `gen_signal`, `stop_one`, `stop_two`, and `null_hand_call`; integration role is giving GDB safe places to inject hand calls and then observe signal delivery.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/call-strs.c`
Purpose: inferior-call testcase for many string arguments and returned strings. Important symbols are `buf`, `bigbuf`, `str_func`, `str_func1`, and `link_malloc`; study note is that concatenation into `bigbuf` gives a deterministic result GDB can verify after a call.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/callexit.c`
Purpose: support program for testing inferior function calls that terminate the process. `callexit()` simply calls `exit(0)`, so the debugger must cope with the inferior disappearing mid hand-call.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/callfuncs.c`
Purpose: broad inferior-call regression suite covering scalar types, strings, arrays, enums, structs, function pointers, many-argument calls, and optional complex numbers. Important symbols are the many global test values plus functions like `t_*`, `sum10`, `cmp10`, `voidfunc`, and `callfunc`; study note is that the file’s value lies in ABI diversity, and comments explicitly describe historical pitfalls around function pointers and prototyped vs non-prototyped float passing.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/cast-call.c`
Purpose: testcase for calling a function with a struct argument and then casting in GDB expressions. Important type is `struct thestruct` and function `f`; the `STOP` comment marks the call site for debugger interaction.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/cast-indirection.c`
Purpose: tiny fixture for cast-and-indirection expression evaluation. Important symbols are global `a` and `a_loc`; integration role is letting GDB inspect pointer dereference semantics cleanly.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/catch-follow-exec.c`
Purpose: exec-follow testcase that replaces itself with `/bin/ls` via `execve`. Important config is the hardcoded `exec_args`; the study point is process-image transition, not normal program execution.
