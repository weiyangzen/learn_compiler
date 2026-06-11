## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_dreg.s`
Exercises Blackfin post-modify 32-bit loads into `R0..R6` using different base pointer registers (`P1..P5`, `SP`, `FP`) and different post increments. Important symbols are `loadsym`, `CHECKREG`, the `DATA_ADDR_*` tables, and the save/restore dance through `I0/I2` so `P3`/`SP` can be reused as loader temporaries. Dependency is the Blackfin simulator plus `testutils.inc`; integration-wise this is a decode/addressing-mode conformance test for `[...] = [ Pbase ++ Preg ]`. Main risk is subtle dependence on update order and pointer aliasing; study it by tracing each base register reset before the next block.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_h_xh.s`
Tests halfword post-modify loads with both zero-extension `(Z)` and sign-extension `(X)`. It reuses the same pointer/register scaffolding as the dword test, but expected results focus on upper 16-bit fill behavior from patterned data words like `0x9405b607`. Integration role is validating simulator handling of `W [ Pbase ++ Preg ]` and extension semantics; the main risk is that the mixed `(Z)`/`(X)` cases and odd offsets obscure which halfword is being consumed.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_ld_lohi.s`
Validates writing post-modify halfword loads directly into register halves via `Rn.L = W[...]` and `Rn.H = W[...]`. The important symbols are the staged pointer resets plus reused registers, because expected values depend on preserving the untouched half of each `R` register across later halfword writes. This integrates as a fine-grained test of partial-register write behavior in the simulator; the main study point is to separate addressing correctness from hi/lo merge correctness.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_hi.s`
Tests storing the high halfword of data registers with `W [ Pn ] = Rm.H`, then reading back into high halves to verify memory contents. `imm32` seeds recognizable hi/lo patterns, `loadsym` places pointers at staggered offsets, and `CHECKREG` confirms only the stored halfword changed. Its integration role is store-side coverage for halfword extraction and memory write routing; risk is that the readback also writes only `.H`, so low halves remain prior state and must be mentally tracked.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dr_lo.s`
Mirror of the previous file for `Rm.L` stores and low-half readback. It uses the same staggered pointer setup and patterned `imm32` values, but now expected registers prove the simulator stored the low 16 bits and preserved upper halves on reload. Main risk is confusion from reusing the same memory tables across multiple phases; study each phase independently.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_dreg.s`
Full 32-bit store/load regression for post-modify addressing with many base registers and increments. Each block writes seven dwords through one base register, resets pointers, then reads them back in a different register order to prove both data placement and post-increment progression. This is an integration test for the ordinary `[...] = Rn` and `Rn = [...]` addressing path; risk is heavy reliance on repeated pointer reinitialization and intentionally overlapping increment patterns.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ldstpmod_st_lohi.s`
Covers mixed halfword stores and loads using both `.L` and `.H` register halves. Unlike the dedicated hi/lo files, this one intentionally interleaves low-half and high-half stores, then reconstructs full registers from memory to validate byte/halfword placement. Integration-wise it is good coverage for partial-register store encoding and merge-on-load behavior; the key study note is that many expected registers combine freshly loaded halves with older untouched halves.

## `sources/binutils-gdb/sim/testsuite/bfin/c_linkage.s`
Minimal stack-frame semantics test for `LINK`/`UNLINK`. It seeds `RETS`, `FP`, and `SP`, calls `SUBR`, clobbers `SP`, then uses `UNLINK` to prove old `FP`, old `RETS`, and stack position are restored; `R6` confirms the call really reached `SUBR`. This integrates as a core ABI/control-flow correctness test, and the main risk is misunderstanding that `UNLINK` restores `RETS` as well as frame state.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_alshft_mix.s`
Mixed regression for arithmetic right shift `>>>=`, logical right shift `>>=`, and left shift `<<=` on positive and negative operands. The file’s value is breadth: it checks sign propagation, zero fill, and overflow-to-zero style cases in one place. Study note: several inline comments are stale or misleading; trust the `CHECKREG` expectations, not the prose comments.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_arith_shft.s`
Systematic arithmetic right-shift coverage for counts `0..31`, split into negative and positive source values and grouped by shift range. Important symbols are just the repeated `imm32`/`CHECKREG` scaffolding; the real structure is the exhaustive progression of expected sign extension. Integration role is simulator correctness for `>>>=`; the main risk is missing that each block intentionally uses a different seed to make byte-lane effects visible.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitclr.s`
Straightforward test of `BITCLR` across all 32 bit positions, starting from `0xffffffff`. It accumulates state across four 8-bit groups, so each later `CHECKREG` verifies both the newly cleared bit and persistence of earlier clears. This integrates as single-instruction ALU coverage; study it as a cumulative mask evolution.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitset.s`
Mirror test for `BITSET`, starting from zero and building byte-striped masks up to `0x80808080`. Important behavior is cumulative set persistence across groups 0-7, 8-15, 16-23, and 24-31. Integration role is basic bit-manipulation decode/execute coverage; risk is low.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittgl.s`
Tests `BITTGL` twice: first to build up a patterned word, then to toggle the same bits back to zero. The second half is important because it validates idempotence over two toggles rather than only one edge. Integration-wise this exercises stateful bit mutation; study note is that the expected progression is easier to read as XOR with a moving mask.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittst.s`
Large CC-flag regression for `BITTST` combined with `BITSET`, `BITCLR`, and `BITTGL`. Each mini-sequence captures `CC` into a register before and after mutation, so this file checks both bit contents and condition-code production. The main risk is register reuse obscuring which value represents a tested bit versus a stored `CC`; integration role is condition-code correctness for bit tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft.s`
Systematic logical left-shift coverage over negative and positive seeds for counts `0..31`. Expected values show that left shifts are purely bitwise and do not preserve sign; overflowed bits are discarded. Integration role is `<<=` execution coverage; study note is that negative/positive sections are intentionally symmetric except for initial top-bit state.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft_astat.S`
Macro-driven ASTAT test for logical left shift. `__do`, `_do`, and `do` recursively generate cases, checking result value and only the expected ASTAT bits (`_AZ`, `_AN`, with the all-bits-set variant masking out `_V`/`_V_COPY` handling). This integrates as status-flag validation rather than value validation; the main study task is to mentally expand the macros and note that the test automatically walks all powers-of-two seeds.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft.s`
Systematic logical right-shift regression for negative and positive seeds across all shift count ranges. Unlike arithmetic shift tests, negative inputs must zero-fill from the left, which the expectations make explicit. Integration role is `>>=` coverage; the structure closely mirrors the left-shift file for comparison.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft_astat.S`
ASTAT-focused companion to the logical right-shift test. The recursive macros start from `0x80000000` and walk rightward, checking when zero or negative status should be asserted after `>>=`. It depends on `test.h` flag constants and `testutils.inc`; the main risk is assembler-time macro complexity rather than runtime behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_nbittst.s`
Tests negated bit-test condition generation via `CC = ! BITTST(...)`. It follows the same pattern as `c_logi2op_bittst.s`, but expected `CC` captures are inverted, so this is specifically about condition-code negation semantics rather than bit mutation itself. Study note: register contents accumulate extra low bits over time, so later checks are not single-bit words anymore.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested.s`
Exercises nested hardware loops using `LSETUP`, `LC0`, and `LC1` with distinct top/bottom labels. The file mixes simple nesting and reloading of loop counters from `P` registers and expressions like `P4 >> 1`, proving nested loop execution counts and instruction sequencing. Integration role is core loop-controller behavior; risk is high if you do not distinguish code between loop top/bottom labels and code that executes once after loop completion.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_bot.s`
Variant of nested-loop testing where inner and outer loops share the same bottom label or partially overlap at the bottom. This stresses the simulator’s handling of loop-bottom retirement and re-entry, which is more fragile than the cleanly nested case. Study note: label reuse such as `end3`/`end4` is the point of the test, not an accident.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_prelc.s`
Nested-loop regression using preloaded `LC0`/`LC1` values instead of immediate `LCx = Preg` assignments on every `LSETUP`. Important symbols are the explicit `LC0 = Rx` / `LC1 = Ry` writes preceding each loop pair. Integration role is proving loop setup consumes current loop counter register contents correctly; risk is counter reuse between phases.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_nested_top.s`
Tests nesting with shared or overlapping top labels rather than shared bottoms. Sequences like `LSETUP ( start3 , end3 )` and `LSETUP ( start3 , end4 )` check how the hardware loop controller prioritizes simultaneous start addresses. This is useful integration coverage for decoder/loop state interactions; study it by marking which instructions belong to one loop versus both.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_overlap.s`
Focuses on partially overlapping loop regions that are neither cleanly nested nor fully shared. The expected register growth shows whether loop counters are decremented and boundaries recognized in the right order under overlap. This is a high-risk area for simulators because control-flow bookkeeping is subtle; the file is essentially adversarial loop-controller coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_div2_lc0.s`
Tests `LSETUP` with `LC0` loaded from `Preg >> 1`, so the loop count comes from a shifted pointer register value. Three sequential loop blocks verify the transformed counts on arithmetic updates. Integration role is the `preg/2` loop-count encoding path for `LC0`; study note is that expected counts come from the half-value, not the original `P` register.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_div2_lc1.s`
Same idea as the previous file, but using `LC1`. Because only one loop controller is active at a time here, it isolates `LC1` semantics from nesting concerns. This integrates as coverage for the second hardware loop counter path.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_lc0.s`
Baseline `LSETUP` test loading `LC0` directly from pointer registers without division. Each short block validates count consumption and register side effects. It serves as the simplest control case for the more complicated nested/overlap loop tests.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_lc1.s`
Direct-`LC1` counterpart to the previous file. It proves the second loop counter behaves the same as `LC0` for straightforward single-loop usage. The only real risk is assuming both counters share identical initialization paths in the simulator without separate verification; this file provides that verification.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_preg_stld.s`
Combines hardware loops with memory streaming and MAC accumulation. `I0/I1/I2/I3` walk `DATA0`/`DATA1`, loop bodies perform parallel loads/stores plus accumulator updates, and later checks validate both memory traversal and arithmetic results. Integration role is broader pipeline coverage: loop control, address updates, load/store ordering, and DSP accumulators all at once.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_prelc.s`
Single-level loop test with preloaded `LC0`/`LC1`, then later direct `LCx = Preg` assignments. It acts as a bridge between simple loop-count tests and the nested preloaded-counter cases. Study note: because `LC0`/`LC1` are live architectural state, later loops intentionally reuse values left by prior code.

## `sources/binutils-gdb/sim/testsuite/bfin/c_loopsetup_topbotcntr.s`
Tests direct programming of loop top (`LT0/LT1`), bottom (`LB0/LB1`), and counter (`LC0/LC1`) registers instead of using `LSETUP`. The third block runs two hardware loops concurrently by explicitly setting both loop-controller register triplets. Integration role is validating the low-level loop register interface the simulator exposes.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_interr_ctl.s`
Operating-environment MMR test for the core event controller. It initializes stacks, programs EVT0–EVT15 and `EVT_OVERRIDE`/`IMASK`, raises interrupts, then reads back `IMASK`, `IPEND`, and `ILAT` through their fixed addresses in `0xFFE02000..0xFFE0210C`. Integration role is simulator support for privileged MMR accesses and interrupt state; risk is environment dependence and reserved-bit behavior.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop.S`
Macro-heavy version of the interrupt-controller MMR test that also uses a hardware loop to bulk-read the EVT table into `DATA0`. Dependencies include `gen_int.inc`, `selfcheck.inc`, `std.inc`, and `mmrs.inc`, which provide symbolic addresses and helper macros like `LD32`. Its role is broader than `c_mmr_interr_ctl.s`: it checks MMR programming plus looped memory transfers from MMR space.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_loop_user_except.S`
User-mode negative test for MMR reads. After bootstrapping vectors and entering user mode, it loops over `0xFFE02034`-area accesses that should fault; the exception handler advances `RETX` and mutates `R4..R7`, so successful completion proves exception delivery and resume. Integration role is protection-model coverage: user code cannot freely read these MMRs.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppop_illegal_adr.S`
Tests recovery from an illegal raw halfword (`.dd 0xffff`) placed after stack operations involving single-register pops/pushes. The exception handler increments `RETX` by 2 and adjusts several registers, while post-checks verify stack contents survived and execution resumed after the illegal word. Integration-wise this is an exception/stack integrity test around privileged or malformed instruction streams.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppopm_illegal_adr.S`
Similar to the prior file, but uses multi-register stack forms like `[ -- SP ] = ( R7:7 )` and `[ -- SP ] = ( R7:6 )` before the illegal halfword. That widens coverage from single-register push/pop semantics to packed push/popm encoding around exception restart. Main risk is that the exact stack layout is implicit; the file validates it by reading back only a sentinel register value.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_timer.S`
Direct read/write test for timer MMRs `TCNTL`, `TPERIOD`, `TSCALE`, and `TCOUNT` in operating mode. `CSYNC` is explicitly inserted before reads, making ordering part of the test rather than an incidental detail. Integration role is basic timer register emulation.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_supervisor.S`
Supervisor-mode interrupt routing test. The boot code installs full event vectors, stays in supervisor mode, raises IVG 2 and 5–15, then checks handler-written registers and saved `I/M` state. Integration role is end-to-end mode and interrupt semantics; the file is useful as a reference for which return instruction (`RTN`, `RTI`, `RTX`) each event type should use.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_user.S`
User-mode execution test that chains DSP, ALU, pointer, and shift operations after entering user mode via `RTI`. Handlers exist mainly to recover from any user-mode exceptions/interrupts, but the main body validates ordinary user-mode instruction execution and architectural register state. Risk is that the arithmetic sequence is dense; integration-wise it is more of a “user mode still executes normal instructions correctly” test than a pure mode-switch test.

## `sources/binutils-gdb/sim/testsuite/bfin/c_mode_user_superivsor.S`
User-mode interrupt/exception interaction test with handlers that mutate `I0..I3` and `M0..M3`. The main body raises many events, then checks the cumulative index/modifier register changes, so the focus is architectural state visibility across user/supervisor transitions rather than scalar `R` register results. Main risk is the file name typo (`superivsor`) and heavy dependence on exact handler side effects.

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ld_ld.s`
Exercises Blackfin parallel issue with DSP MAC instructions and two simultaneous loads (`||`). Important symbols are accumulators `A0/A1`, pointer/index registers (`I0/I1/P1/P2`), and mixed packed arithmetic later in the file (`+|+`, `-|-`). Integration role is pipeline/scheduler correctness: MAC results, load side effects, and register writes must all retire in the proper slots.

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_1.s`
Variant of the previous file that mixes MAC operations with fullword loads and stores in the parallel issue slots. The test checks that memory writes do not interfere with accumulator updates or concurrent loads. Study note: later phases intentionally read back data affected by earlier stores, so this is also a memory hazard test.

## `sources/binutils-gdb/sim/testsuite/bfin/c_multi_issue_dsp_ldst_2.s`
Another multi-issue DSP test, but using byte loads `B [ Pn ++ ] (X)` alongside parallel stores and MACs. This specifically adds sign-extension behavior for byte loads to the already complex issue/ordering matrix. Integration role is strong coverage for byte-load decode, sign extension, and parallel pipeline interactions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pcpr.s`
Tests `CALL ( PC + P2 )` as a computed relative-call mechanism. Each target rewrites `P2` to the next displacement and returns, creating a call chain that eventually reaches `END`. Integration role is program-control decode for PC-relative register-assisted calls; study note is that the short `JUMP.S` scaffolding prevents falling through unintended labels.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_call_pr.s`
Minimal `CALL ( P1 )`/`RTS` regression. `SUBR` sets `R1`, returns, and the code after `RTS` in the subroutine is deliberately dead. This is basic indirect-call coverage for pointer-register targets.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_clisti_interr.S`
Timer-interrupt masking test for `CLI`/`STI`. It programs timer MMRs with helper macros `WR_MMR`/`RD_MMR`, leaves interrupts disabled while the timer runs, confirms no handler-visible service occurred, then reenables events. Integration role is precise interrupt-mask semantics under an operating-mode simulator; risk is timing sensitivity, hence the many `NOP`s and `CSYNC`s.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_csync_mmr.S`
Focused ordering test that writes timer MMRs and immediately reads them back, relying on `CSYNC` to make the writes visible. It is essentially the same register sequence as `c_mmr_timer.S`, but here the barrier is the feature under test. This integrates as memory-mapped control-flow synchronization coverage.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_except_rtx.S`
Direct exception-return test. It manually installs `exception_handler` into EVT3, enters user mode, triggers illegal `.dd 0xFFFFFFFF` words, and has the handler advance `RETX` by four bytes so execution resumes after the faulting word. Integration role is exact `RTX`/`RETX` semantics under user-mode exceptions.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_excpt.S`
Tests the explicit `EXCPT 2` instruction and exception dispatch to `XHANDLE`. The handler simply seeds `R0..R3`, so passing proves the exception trap route and return path. It is a compact supervisor-mode exception-control test.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pcpr.s`
Program-control test for `JUMP ( PC + P2 )`. Like the call version, it uses self-modifying displacement in `P2` to walk a chain of labels and then branch to `END`. Integration role is PC-relative computed-jump correctness without return-state handling.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_jump_pr.s`
Indirect jump regression across several pointer registers (`P1`, `P2`, `FP`, `P4`, `P5`). Dead instructions after jumps make it clear whether control transferred correctly. This is basic decode/execute coverage for `JUMP ( Preg )`.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_nop.s`
Very small pipeline-visibility test for `NOP`. It writes `I0..I3` and `P2..P5`, inserts one or two `NOP`s, then moves values back into `R` registers. Integration role is confirming `NOP` neither changes state nor breaks simple register write visibility.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_raise_rt_i_n.S`
Operating-mode regression for `RAISE` events that return via both `RTN` and `RTI`. It is structurally close to `c_mode_supervisor.S`, but explicitly frames itself around “raise rtn/rti” behavior and uses the operating simulator environment. Study note: handler bodies are the same kind of state-stamping used by other mode tests, so compare this file against `c_mode_supervisor.S` if behavior seems redundant.

## `sources/binutils-gdb/sim/testsuite/bfin/c_progctrl_rts.s`
Manual `RETS`/`RTS` control-flow test. The main code seeds `RETS` with `SUBR`, `RTS` jumps there, and `SUBR` reseeds `RETS` to `STOP` before returning. Integration role is making sure `RTS` obeys the architectural return-address register rather than any hidden call stack.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_neg_pr.s`
Arithmetic test for pointer-register subtraction `Preg -= Preg`. It walks each source register as the subtractor and checks the resulting 32-bit pointer values, including negative results represented in two’s complement. Integration role is pointer ALU coverage; main study point is that results are full 32-bit values, not address-size-truncated halves.

## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_sft_2_1.s`
Tests pointer-register shifts: copy, `<< 2`, `>> 2`, and `>> 1` across many `P` registers including `SP` and `FP`. It validates that pointer arithmetic instructions preserve full-width semantics and can freely move between pointer registers. Integration role is decode/execute coverage for pointer shift forms; risk is only that reused destination registers make each block stateful.
