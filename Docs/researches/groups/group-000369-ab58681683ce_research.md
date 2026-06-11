## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.S`
Hand-authored compiler output used to pin down an AMD64 prologue shape that mixes frame setup, multiple callee-saved pushes, large stack allocation, stack protector loads from `%fs:40`, and CET `endbr64`. Key symbols are `bar`, `foo`, and `main`; the important ABI metadata is the `.cfi_*` stream around `foo`, especially register-save offsets appearing after the pushes/allocation. Integration role is to test GDB prologue skipping/unwind analysis against real assembly, not source-level intent. Main risk is brittleness to exact codegen conventions, so study the `.cfi_offset` ordering, canary slot `-56(%rbp)`, and the large local byte array layout.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-extended-prologue-analysis.c`
Minimal source that forces `foo` to allocate stack space and emit an extended prologue; `bar` is `noinline` to keep calls visible and `volatile char s[256]` prevents stack elision. Important behavior is the loop filling `s`, then summing four `bar` calls into `a`. It depends only on standard C and compiler attributes, and serves as the source provenance for the paired `.S` file. Study note: the comment documents the exact prologue shape GDB is expected to skip through before CFI becomes sufficient for unwinding.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-frameptr-vecreg-unwind.c`
Tests unusual unwind state where the frame pointer is temporarily described as living in `%xmm0` via inline asm and `.cfi_register %%rbp, %%xmm0`. Important symbols are `test_function`, `dummy`, and the `break-here` comment between the fake prologue and pseudo-epilogue. Dependency is GCC inline asm plus CFI directives; integration role is validating GDB’s ability to unwind when CFA/frame state references a vector register instead of a GPR. Risk is compiler sensitivity around clobbers and frame-pointer handling, so the interesting study point is the manual save/restore contract around `%rbp`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-gs_base.c`
Trivial `main` returning 0; purpose comes entirely from the filename/comment: it is just an inferior for `fs_base`/`gs_base` inspection. There are no meaningful symbols beyond `main` and no runtime dependencies. Integration role is to provide a stable process image with no code noise. Study note: all interesting behavior must come from the debugger/OS register context, not the program.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-i386-address.S`
Tiny 32-bit style assembly stub that pushes `0xdeadf00d`, copies `%esp` to `%ebx`, and traps with `int3`. Purpose is to expose i386-address semantics under an amd64 test harness, likely around stack/address display. Important symbols are `_start` and the immediate constants/register setup. No CFI or libc dependencies; the integration value is exact control of register/stack state at the trap. Risk is architecture-mode sensitivity because it relies on 32-bit registers and a raw entrypoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-init-x87-values.S`
Bare assembly used to sample x87 state before and after first x87 instructions. `_start` and `main` are both labels, with `fwait` and `fld1` separated by `nop`s to create distinct stop points. No external dependencies; integration role is testing GDB’s initial x87 control/status register reporting before the inferior has used x87. Study note: the `nop` staging is the real test scaffold.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.S`
Large pregenerated assembly plus hand-edited DWARF CFI/loc/debug sections for a test where one middle frame (`func2`) has invalid stack-unwind data. Important symbols are the call chain `func1`..`func5`, `breakpt`, `make_invalid_ptr`, and especially the `func2` FDE using `DW_CFA_def_cfa_expression` that dereferences `%rdi`. Dependencies include raw `.debug_frame`, `.eh_frame`, `.debug_info`, `.debug_loc`, and syscalls/assert helpers compiled in. Integration role is to verify GDB backtrace resilience when unwind info points into unmapped memory. Main risk is extreme brittleness: any address/layout mismatch breaks the intended malformed-CFI scenario, so the key study target is the custom FDE for `func2`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-middle.c`
Source counterpart for the invalid-stack-middle test: it manufactures an unmapped pointer via `mmap`/`munmap`, passes it through `func1`→`func2`, and hits `breakpt` deeper in the chain. Important helpers are `make_invalid_ptr`, the linear call stack, and assertions around `MAP_FAILED`/`munmap`. Integration role is to define the control-flow and invalid pointer provenance, while the paired `.S` injects the bad unwind semantics. Study note: by itself the C source is ordinary; the real risk comes from the assembly-side CFI mutation.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-invalid-stack-top.c`
Similar invalid-pointer setup, but here `func2` actively loads the invalid pointer into `%rsp` and `%rbp` using inline asm, then exposes a global `breakpt` label. Key symbols are `global_invalid_ptr`, `func1`, `func2`, and `make_invalid_ptr`; dependencies are `mmap`, `munmap`, and inline asm. Integration role is testing GDB behavior when the top frame itself has an invalid stack/frame pointer rather than a bad middle-frame unwind rule. Risk is deliberate UB and possible toolchain/runtime sensitivity around clobbering stack/frame registers.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-lam.c`
Exercises Intel Linear Address Masking setup and tagged pointers. `main` enables tagged addressing with `syscall(SYS_arch_prctl, ARCH_ENABLE_TAGGED_ADDR, 6)`, creates `pi_tagged` by setting bit 60, then alternates writes through tagged and untagged pointers around a breakpoint comment. Dependencies are Linux `arch_prctl`, `<asm/prctl.h>`, and `assert_perror(errno)`. Integration role is validating that GDB understands tagged user pointers when LAM is enabled. Study point: comments say “LAM 57” while the bit manipulation uses bit 60, so the exact architectural interpretation matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.S`
Pregenerated optimized assembly with DWARF for a case where a large struct variable `v` is optimized out into a piecewise constant location description. Functionally `main` just returns 0, but `.debug_info` encodes `v` as `DW_OP_lit0`, `DW_OP_piece 4`, `DW_OP_piece 0x400`. Integration role is testing GDB’s repeated handling of optimized-out / piecewise variables rather than executable behavior. Study note: the interesting payload is the DIE for `v`, not the machine code.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-optimout-repeat.c`
Tiny source declaring an anonymous struct with `int i; int xxx[0x100];` initialized as `v = {0}` and returning `v.i`. Purpose is to induce optimizer-driven disappearance of most of `v` while retaining debug metadata. No dependencies beyond standard C. Study note: paired `.S` is the meaningful artifact; source just explains why the debug entry describes a mostly constant, non-materialized object.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-skip.S`
Deliberately tiny assembly fixture for prologue-skipping edge cases. `pushrbp` expands to `push %rbp; mov %rsp,%rbp; nop`, and `minsym` is a minimal symbol bracketed by `nop`s and `hlt`s with byte-offset comments documenting exact addresses. No dependencies or DWARF; integration role is probing GDB’s raw instruction-based prologue skip and minimal-symbol behavior. Study point: address comments `/*0*/`, `/*1*/`, etc. are part of the contract.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.c`
Source that triggers a variadic-function prologue saving XMM argument registers. Important symbols are global volatile `v` and `fail`, `func(int i, ...)`, `marker`, and `main`; execution calls `func(1)`, sets `fail = 1`, then hits `marker`. Integration role is to generate a prologue where saving `%xmm0`..`%xmm7` is conditional on `%al`, exercising GDB prologue analysis around varargs SSE save areas. Study note: the function body is trivial; the prologue shape is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-prologue-xmm.s`
Pregenerated assembly/DWARF for the variadic-XMM prologue case. `func` allocates 72 bytes, spills GPR varargs homes, conditionally saves `%xmm0`..`%xmm7` with `movaps`, then stores `i` into global `v`; debug info describes `func`, `marker`, `main`, and globals `v`/`fail`. Integration role is exact instruction-and-CFI input for GDB’s amd64 prologue skip logic. Risk is codegen brittleness around varargs ABI details and the `%al`-guarded XMM save block.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind-asm.S`
Assembly test for pseudo-register unwinding of callee-saved `%rbx`. `callee` uses normal CFI, saves caller `%rbx` on stack with `.cfi_offset rbx, -24`, loads a sentinel `0x2021...2627` into `%rbx`, and stops at `break_here_asm`; `caller` sets `%rbx` to `0x1011...1617`, calls `callee`, and returns that value in `%rax`. No libc dependency; integration role is to verify GDB reconstructs caller-visible pseudo register state during unwind. Study note: the sentinel constants are the observable oracle.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo-unwind.c`
C harness for the pseudo-unwind assembly. It declares `uint64_t caller(void)`, captures its result in `main`, and passes it to empty `break_here_c`. Integration role is just to connect the assembly routine to a normal program flow and provide a C breakpoint site. Study point: all interesting semantics live in the paired `.S`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-pseudo.c`
Exercise for low-byte/word/dword pseudo-register views on amd64. `data[]` is loaded into fixed-register variables (`eax`..`edi`, `r8`..`r15`) via inline asm, then several `nop` breakpoints and write-back asm blocks let tests read/modify partial registers and confirm propagation back to memory. Dependencies are GCC register variables and inline asm. Integration role is strong: it makes register liveness explicit so debugger writes are not optimized away. Risk is compiler sensitivity around fixed-register vars, hence the explicit input/output constraints.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack-corefile.c`
Creates a CET/shadow-stack fault on purpose. `function` reads the shadow stack pointer with `rdsspq`/`rdsspd`, prints it, flushes stdout, then executes a raw `ret` before normal epilogue to trigger a control-flow exception; `main` just calls `function`. Dependencies are inline asm and stdio. Integration role is producing a crash/corefile with known SSP state for GDB inspection. Risk is hardware/ABI dependence on shadow-stack support and the deliberate malformed return path.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-shadow-stack.c`
Small stepping fixture for shadow-stack displaced-step tests. `call2` returns 42 at a marked breakpoint, `call1` tail-calls into `call2`, and `main` inserts a leading `nop` before `call1` to stabilize the post-`runto_main` PC. No dependencies beyond standard C and inline asm. Study note: comments show the file is about deterministic stop placement, not algorithmic behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-expressions.S`
SystemTap SDT probe fixture focused on parsing operand expressions. Uses `STAP_PROBE1` with unary `!`, unary `-`, bitwise `~`, nested arithmetic, and bitwise `&`/`|` forms embedded in probe argument strings. Depends on `<sys/sdt.h>` and raw assembler macro expansion. Integration role is validating GDB’s parser for AMD64 stap expression syntax, not runtime semantics. Risk is parser ambiguity; study the exact strings like `8@$100-(($8+$10)-$50)+...`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-optional-prefix.S`
Another SDT probe parser test, this time for optional size/sign prefixes and malformed forms. `main` sets up stack locations, emits probes like `(%rsp)`, `8@(%rsp)`, `-1@$-8`, and intentional failures `-7@$16`, `23-@$16`. Dependency is `<sys/sdt.h>`. Integration role is checking that GDB accepts legal optional-prefix encodings and rejects bad ones. Study note: the invalid probes are as important as the valid ones.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-three-arg-disp.S`
Compiler-generated assembly with embedded `.note.stapsdt` note whose probe argument string was customized to `-4@-4(%rbp,%eax,0)`. Important pieces are label `990` for the probe site, the note payload, and the explicit `.stapsdt.base` comdat definition. Integration role is testing three-argument displacement parsing in stap notes. Study note: runtime code is trivial; the note section string is the artifact under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-three-arg-disp.c`
Source provenance for the previous file: `main` initializes local `a = 10` and emits `STAP_PROBE1(test, three_arg, a)`. Comment explicitly says this file is not used directly and the `.S` is authoritative. Integration role is documentary, explaining the original source before note-string tweaking.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.S`
Similar stap-note fixture, but the probe operand was rewritten from `-4@-4(%rbp)` to equivalent “triplet displacement” syntax `-4@-4+16-16(%rbp)`. Important content is again the `.note.stapsdt` string payload and surrounding probe labels. Integration role is ensuring GDB normalizes/evaluates additive displacement triplets correctly. Study note: comments preserve the original form for comparison.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-triplet.c`
Source provenance for the triplet test: `main` sets `int a = 10` and emits `STAP_PROBE1(test, triplet, a)`. Not used directly; paired assembly is the real test input. Useful only for understanding the original untweaked probe.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-stap-wrong-subexp.S`
Negative parser fixture for malformed SystemTap expressions. Probes include bad subexpressions such as `-4@$-3($4+$3)` and `-4@$-3+($22/$2)-$16`, intended to trigger parser rejection paths. Depends on `<sys/sdt.h>`. Integration role is explicitly failure-oriented: it checks diagnostics/robustness, not execution behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.S`
Pregenerated optimized C++ assembly/DWARF for one side of a cross-file tailcall test. It defines `_Z1gi` (`g(int)`) storing into volatile `v`, and `main` calling `_Z1fi`; DWARF includes a declaration DIE for `f` plus a `DW_TAG_GNU_call_site` describing the call argument `1`. Integration role is to let GDB reconstruct call-site/tailcall chains even if linkage-name data is sparse or split across translation units. Study note: the debug info, especially the abstract `f` declaration and call-site DIE, is the payload.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.cc`
C++ source defining volatile global `v`, noinline/noclone `g(int)` that stores `x`, and `main` that calls external `f(1)`. Dependencies are just C++ ABI name mangling and attributes. Integration role is half of a split tailcall scenario where `f` is defined elsewhere. Study point: `main` has no explicit return, matching old-style minimal test code.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.S`
Other half of the split C++ tailcall test. `_Z1fi` increments `%edi` and jumps directly to `_Z1gi`; DWARF encodes this as `DW_TAG_GNU_call_site` with `DW_AT_GNU_tail_call` and a parameter value expressed as `DW_OP_GNU_entry_value(reg5) + 1`. Integration role is validating tailcall reconstruction and argument value recovery across a sibling call. Study note: the location list for parameter `x` transitions from live register to derived entry-value, which is central.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.cc`
Simple noinline/noclone C++ definition of `f(int)` that calls external `g(x + 1)`. Its sole purpose is to induce optimized sibling-call codegen in the paired assembly. No other dependencies. Study note: the source is straightforward; the paired DWARF tailcall metadata is what matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.S`
Pregenerated optimized assembly/DWARF for a tailcall chain involving a `noreturn` callee. `noret` calls `abort`, `mayret` conditionally calls `noret`, `tailcall` is just `jmp mayret`, and `main` calls `tailcall(1)`; DWARF includes ordinary and tail call-site DIEs plus entry-value locations for parameters. Integration role is testing that GDB handles tailcalls correctly even when one path never returns. Risk is mixed control-flow: `mayret` has both `ret` and nonreturning call paths, so call-site interpretation must follow the correct edge.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-noret.c`
Source for the noreturn-tailcall case. Global volatile `v = 1` forces `mayret` down the `noret(x)` path; attributes `noinline`, `noclone`, and `noreturn` are key to preserving structure. Integration role is to generate a sibling call into a function that conditionally ends in `abort()`. Study note: because `v` is initialized true, normal runtime never reaches `main`’s return.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.S`
Pregenerated assembly/DWARF for a simpler returning tailcall: `f` is optimized into `jmp g`, `main` calls `f` twice, then writes `v = 3`. DWARF models the `f -> g` edge as a GNU tail call and `main` has two ordinary call-site DIEs for the two `f` calls. Integration role is verifying frame/call-site behavior for repeated sibling calls that do return. Study note: the two calls from `main` give GDB a chance to distinguish call instances.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.c`
Source defining volatile `v`, noinline/noclone `g()` assigning `2`, `f()` calling `g()`, and `main()` calling `f()` twice then setting `v = 3`. The interesting effect is the optimizer’s conversion of `f` into a tail jump. No dependencies beyond compiler attributes. Study note: comments `/* first */` and `/* second */` likely anchor debugger expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.S`
Optimized assembly/DWARF for recursive self-tailcall analysis. `a` loops over global `i`, uses inline `nop;nop;nop` as a marker, recursively jumps back when `1 <= i <= 10`, and may tailcall `b`; DWARF includes two `DW_TAG_GNU_call_site` entries, one self-tailcall and one call to `b`. Integration role is testing GDB’s handling of self tailcalls and entry-value arguments in recursive/sibling-call optimized code. Study note: labels `.L5`, `.Lfirsttailcall`, and `LVL2` are the anchors to inspect.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-self.c`
Source for the self-tailcall scenario. `a(int q)` inserts inline `nop`s, mutates global `i`, recursively calls `a(i)` when `i` is in `[1,10]`, and calls `b()` if `i == 0`; `c(int)` is a simple helper returning `q+1`. Integration role is to create optimizer-visible recursion and an alternate tail edge. Risk is optimizer-dependent transformation of recursion into loops/jumps, which is why the paired `.S` is the stable artifact.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-watchpoint-downgrade.c`
Very small data-layout fixture: defines `struct struct_type { unsigned long long array[100]; }` and global `global_var`, then empty `main`. Purpose is to give GDB a large aligned watchable object for hardware/software watchpoint downgrade tests. No dependencies or behavior beyond object layout. Study note: only the global symbol and size matter.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-analyze-prologue.S`
Comprehensive ARC assembly corpus for prologue-analysis tests. It defines dozens of small functions covering standard and short prologues, FP/SP-relative saves, `enter_s`, branches in prologues, loops, predicated instructions, writeback stores, half/byte stores, relative-register stores, `push_s`, odd `sub`/`mov` forms, duplicate stores, dynamic-stack/allocation cases, and a `main` that calls every variant. Integration role is essentially a specification-by-example for `arc_analyze_prologue`; each function isolates one rule or stop condition. Main risk is maintainability because semantics are encoded only in comments and exact instruction sequences, so study by grouping functions by feature rather than linearly.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-dbnz.S`
ARC fixture for decrement-and-branch instruction behavior. `main` exercises `dbnz`, `dbnz.d`, and multiple labels (`dbnz1`..`dbnz4`) with comments documenting expected `r0` values after decrement and delay-slot execution. No external dependencies. Integration role is validating GDB’s understanding of `dbnz` control flow and delay-slot state updates. Study note: comments define the oracle more than the final `mov r0,0`.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-decode-insn.S`
Large instruction-decoding matrix for ARC branch/jump forms. It defines compile-time constants describing expected targets, delay-slot presence, and condition codes for many forms of `j`, `jcc`, `jl`, `jlcc`, `b`, `bbit`, `bcc`, `bi`, `bl`, `brcc`, `jli_s`, `leave_s`, and `lpcc`, with per-test `*_start`/`*_end`/`*_target` symbols. Integration role is explicit decoder validation: the assembly embeds its own expected metadata for the test harness to compare against GDB decoding. Risk is sheer breadth and macro-guard complexity; study it as a catalog of encoding families.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-disassembler-options.s`
Minimal ARC disassembly option fixture. It defines `foo` containing `lr r0, [tlbpd0]`, likely chosen because disassembly output depends on option handling for register names/aux registers. No runtime behavior or dependencies beyond assembler syntax. Study note: the single instruction is the test payload.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arc-tdesc-cpu.xml`
Target description XML for ARC HS. It declares architecture `arc:HS` and two features: core registers `r0`..`r25`, `gp`, `fp`, `sp`, `ilink`, `r30`, `blink`, `lp_count`, `pcl`; and aux registers `pc`, `status32`. Integration role is feeding GDB a deterministic register set/order/bitsize definition. Risk is compatibility sensitivity: register naming/order here must match remote protocol expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-bl-branch-dest.c`
Tiny ARM source where `main` calls static `foo(10)` and returns. Purpose from filename is likely validating computed branch destination for `bl`; code is intentionally minimal to isolate a single call site. No dependencies beyond standard C. Study note: only the call edge matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-cmse-sgstubs.c`
Tests ARM CMSE secure gateway stubs by manually placing `func` into `.gnu.sgstubs` via inline asm. Important symbols are `__acle_se_func`, `func`, `fun1`, and `main`; `func` consists of `nop @sg` and a branch to `__acle_se_func`. Dependency is ARM assembler section control and `printf`. Integration role is to give GDB a real SG stub section/function to inspect/step through. Risk is target/toolchain dependence on CMSE-aware syntax and section semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-disp-step.S`
Rich ARM/Thumb displaced-stepping fixture covering calls/returns, plain branches, `ldr [pc]`, `ldm/stm` with `pc`, literal loads, `cbz/cbnz`, `adr`, `pop {pc}`, `str pc`, and `add rn, pc`, with many named labels marking expected stop sites. It is conditionalized on `__thumb__` and `__thumb2__`, so one source feeds multiple ISA variants. Integration role is broad debugger single-step validation over PC-relative and control-transfer corner cases. Study note: named labels like `test_pop_pc_*_right/wrong` encode correctness expectations directly in control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-neon.c`
Generates many ARM NEON vector types and homogeneous vector aggregates, with helper functions that simply return vector/HVA arguments unchanged. Important configuration is the `DEF_FUNC1`/`DEF_FUNC2` macros and the initialized global examples for 64-bit, 128-bit, and HVA layouts. Integration role is ABI/debug-info coverage for NEON register passing and pretty-printing. Risk is architecture/compiler dependence on NEON type lowering and aggregate classification.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-asm.S`
ARM assembly pseudo-unwind test for VFP callee-saved register `d8`. `callee` saves `d8` with `vpush`, loads a sentinel from `value_callee`, stops at `break_here_asm`, restores `d8`, and returns; `caller` loads `value_caller` into `d8`, calls `callee`, then returns the saved value through `r0`/`r1`. CFI uses standard register names (`d8`). Integration role is validating unwind recovery of caller-visible FP/SIMD register state. Study note: watch the `.cfi_offset d8, -16` contract.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy-asm.S`
Same overall scenario as the previous file, but the CFI uses legacy DWARF register number `80` for `s16` instead of raw register name `d8`. It saves/restores only `s16` and returns its low 32-bit value in `r0` with `r1 = 0`. Integration role is backward-compatibility coverage for obsolete ARM VFP numbering in unwind info. Study note: the comment explicitly defines the compatibility angle.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy.c`
C harness for the legacy pseudo-unwind assembly. It declares `caller`, wraps it in `caller_trampoline` forced to ARM mode with `__attribute__((target("arm")))`, then passes the result to `break_here_c`. Integration role is ensuring the test executes in ARM state and provides a C breakpoint site. The interesting semantics remain in the paired assembly.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind.c`
Same harness shape as the legacy version but intended for the non-legacy assembly file. Key symbols are `caller`, `caller_trampoline`, `break_here_c`, and `main`; `target("arm")` again forces ARM-state codegen. Integration role is ordinary glue for the VFP pseudo-unwind test.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pthread_cond_timedwait-bt.c`
Multithreaded backtrace fixture. `fun` computes an absolute timeout from `gettimeofday`, blocks in `pthread_cond_timedwait`, then would assert/unlock; `main` locks a mutex, starts the thread, locks again, stops at `breakhere`, and later tries `pthread_join`. Dependencies are `pthread`, `sys/time`, `unistd`, and `assert`. Integration role is to create a blocked thread inside libc synchronization for ARM backtrace/unwind testing. Risk: timing/scheduling sensitivity is controlled by holding the mutex before the worker waits.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-single-step-kernel-helper.c`
Exercises ARM kernel user helper pages. It reads the helper version from fixed address `0xffff0ffc`, defines `kernel_user_get_tls` as a function pointer at `0xffff0fe0`, and calls it in a loop. Integration role is checking GDB single-stepping across kernel helper veneers mapped into user space. Risk is strict Linux/ARM ABI dependence on those helper addresses existing.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/avr-flash-qualifier.c`
AVR-specific qualifier test for `__flash` address space. Defines `const __flash char data_in_flash`, a function taking `const __flash char *`, and in `main` creates a flash-qualified pointer then calls `pass_to_function(&data_in_flash)` at a breakpoint comment. Integration role is validating type printing/conversions and debugger understanding of flash-qualified pointers. Study note: behavior is trivial; type qualifiers are the substance.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-abi.c`
PowerPC e500 SPE ABI exercise. It defines many 64-bit vector globals, initializes dummy vector values, and `vec_func` accepts a long mixed vector parameter list, performs SPE intrinsics like `__ev_and`/`__ev_or`, then returns a vector; `main` populates arguments with `__ev_create_*` helpers and calls `vec_func`, with comments documenting which arguments should go in registers vs stack. Dependencies are `<spe.h>` and SPE intrinsics. Integration role is strong ABI coverage for argument passing, return values, and register inspection. Risk is target-specific compiler lowering of SPE vector types.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-prologue.c`
e500 prologue-skip test using inline assembly to define `arg_passing_test2`. The assembly prologue includes `stwu`, save of `r31`, `mr 31,1`, then non-obvious instructions `mr 0,3` and `stb 0,8(31)` before epilogue; comments state the challenge is getting past those when analyzing the prologue. Integration role is to verify GDB can skip through argument-save/setup noise in PowerPC EABI/SPE-style frames. Study note: the inline asm function is the whole test.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/e500-regs.c`
Another SPE register test. `vector_fun` creates and combines vector values with `__ev_create_s32` and `__ev_and`; `main` sets up a line `a = 9` explicitly so a `next` can refetch registers before later vector ops clobber them, then calls `vector_fun`. Dependencies are `<spe.h>` and `stdio.h`. Integration role is debugger register refresh/inspection for SPE vector state. Study note: comments about preserving vector registers are part of the test design.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/gdb1291.s`
Pregenerated SH assembly from old GCC used to stabilize a historical prologue test. `_main` prints `"hello world\n"` then calls `_sub1` and `_sub2`; `_sub1` allocates 256 bytes via two `add #-128,r15`, while `_sub2` allocates 260 bytes via a single `sub` from a literal. Integration role is comparing debugger behavior on two stack-allocation encodings that should mean nearly the same thing. Study note: comments explain the file is frozen specifically to avoid compiler drift.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/gdb1431.s`
Essentially the same SH assembly pattern as `gdb1291.s`, likely for another historical bug/regression identifier. `_sub1` and `_sub2` again differ in how stack space is allocated. Integration role is the same class of stable, compiler-independent prologue input. Study note: treat it as a separate regression fixture, not new functionality.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/gdb1558.c`
Very small C program with K&R-style function definitions: `sub1` and `sub2` print messages, `main` calls both. Dependencies are only `stdio.h`. Integration role is likely historical regression coverage for symbol/prologue/debug handling on old-style C. Risk is intentionally loose typing/old syntax, which may trigger warnings on modern compilers but is part of the test shape.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-attach-see-vdso.c`
Simple attach target that just calls `pause()` and returns 1. Purpose is to keep a live i386 process around long enough for GDB to attach and inspect mappings such as vDSO/vsyscall. Dependency is `unistd.h`. Study note: no code behavior beyond blocking is relevant.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-avx.c`
AVX register-state test for YMM registers. It defines aligned `v8sf_t` data, duplicates it with `precise_aligned_dup`, loads chunks into `%ymm0`..`%ymm7` and on x86-64 `%ymm8`..`%ymm15`, stops at a breakpoint, then writes registers back to memory and prints `"Bye!"`. Dependencies are `"nat/x86-cpuid.h"` and included allocator helper `"precise-aligned-alloc.c"`. Integration role is validating GDB read/write of AVX register state and memory round-tripping. Risk is alignment and CPU-feature dependence; comments explain why 32-byte alignment is mandatory.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-avx512.c`
Broader AVX-512 fixture covering mask registers `k1`..`k7`, `zmm0`..`zmm31`, and derived YMM/XMM views. `have_avx512()` checks CPUID bits `OSXSAVE` and `AVX512F`; helper functions move `k_data` and `zmm_data` between memory and registers, with seven breakpoint `nop`s separating scenarios, and a final `vpternlogd`/`vzeroupper` sequence. Integration role is comprehensive register-view validation across AVX-512 widths and aliases. Risk is strong hardware/OS support dependence and dual 32-bit/64-bit register-count branching.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-bp_permanent.c`
Permanent-breakpoint/prologue fixture. `main` calls `standard()`, which is defined in inline assembly as a normal frame setup (`push %rbp`/`mov %rsp,%rbp` or 32-bit equivalent), pushes one callee-saved register, then executes `int3` before `leave`/`ret`. It also abstracts symbol naming via `SYMBOL_PREFIX`. Integration role is testing breakpoint handling inside a canonical prologue with architecture-dependent symbol spelling. Study note: the inline asm body is tiny but exact.

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-cfi-notcurrent.S`
32-bit assembly testing asynchronous unwind tables when CFI state changes are not “current” in the intuitive control-flow sense. `f` is `stdcall`-like and returns with `ret $4`; `g` manipulates `%esp` around a call to `f` and updates `.cfi_def_cfa_offset` multiple times; `main` just calls `g` and adds 1. Integration role is ensuring GDB trusts the PC-appropriate CFI row rather than simplistic current-stack assumptions. Study point: the interesting part is the sequence of CFA offset changes around `call f` and stack pointer adjustments.
