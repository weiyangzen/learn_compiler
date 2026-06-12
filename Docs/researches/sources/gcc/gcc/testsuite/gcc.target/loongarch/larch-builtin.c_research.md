# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/larch-builtin.c

## Purpose
This file is a GCC testsuite compile-only testcase named `larch-builtin.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is test_rdtime_d, __rdtime_d, test_rdtimeh_w, __rdtimeh_w, test_rdtimel_w, __rdtimel_w, test_movfcsr2gr, __movfcsr2gr, test_movgr2fcsr, test_cacop_d, and 51 more.

## Important APIs/data structures
- Function definitions in the file: test_rdtime_d, test_rdtimeh_w, test_rdtimel_w, test_movfcsr2gr, test_movgr2fcsr, test_cacop_d, test_cpucfg, test_asrtle_d, test_asrtgt_d, test_lddir_d, test_ldpte_d, test_crc_w_b_w, test_crc_w_h_w, test_crc_w_w_w, and 23 more.
- Target-specific builtin or intrinsic entry points: __rdtime_d, __rdtimeh_w, __rdtimel_w, __movfcsr2gr, __movgr2fcsr, __cacop_d, __cpucfg, __asrtle_d, __asrtgt_d, __lddir_d, __ldpte_d, __crc_w_b_w, __crc_w_h_w, __crc_w_w_w, and 23 more.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 24 `return` site(s).
- Final validation is delegated to testsuite scans such as test_rdtime_d:.*rdtime\\.d.*\\.size test_rdtime_d, test_rdtimeh_w:.*rdtimeh\\.w.*\\.size test_rdtimeh_w, test_rdtimel_w:.*rdtimel\\.w.*\\.size test_rdtimel_w, test_movfcsr2gr:.*movfcsr2gr.*\\.size test_movfcsr2gr, test_movgr2fcsr:.*movgr2fcsr.*\\.size test_movgr2fcsr, test_cacop_d:.*cacop.*\\.size test_cacop_d, and 31 more, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test_rdtime_d, __rdtime_d, test_rdtimeh_w, __rdtimeh_w, test_rdtimel_w, __rdtimel_w, test_movfcsr2gr, __movfcsr2gr, test_movgr2fcsr, test_cacop_d, test_cpucfg, __cpucfg, and 49 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- `larchintrin.h` supplies the LoongArch intrinsic declarations that tie source calls to backend builtins.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially test_rdtime_d:.*rdtime\\.d.*\\.size test_rdtime_d, test_rdtimeh_w:.*rdtimeh\\.w.*\\.size test_rdtimeh_w, test_rdtimel_w:.*rdtimel\\.w.*\\.size test_rdtimel_w, test_movfcsr2gr:.*movfcsr2gr.*\\.size test_movfcsr2gr, test_movgr2fcsr:.*movgr2fcsr.*\\.size test_movgr2fcsr, test_cacop_d:.*cacop.*\\.size test_cacop_d, test_cpucfg:.*cpucfg.*\\.size test_cpucfg, test_asrtle_d:.*asrtle\\.d.*\\.size test_asrtle_d, and 29 more, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __rdtime_d, __rdtimeh_w, __rdtimel_w, __movfcsr2gr, __movgr2fcsr, __cacop_d, __cpucfg, __asrtle_d, __asrtgt_d, __lddir_d, __ldpte_d, __crc_w_b_w, and 25 more integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate test_rdtime_d:.*rdtime\\.d.*\\.size test_rdtime_d, test_rdtimeh_w:.*rdtimeh\\.w.*\\.size test_rdtimeh_w, test_rdtimel_w:.*rdtimel\\.w.*\\.size test_rdtimel_w, test_movfcsr2gr:.*movfcsr2gr.*\\.size test_movfcsr2gr, and 33 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "test_rdtime_d:.*rdtime\\.d.*\\.size test_rdtime_d" 1 { target { loongarch64*-*-* } } } } */, /* { dg-final { scan-assembler-times "test_rdtimeh_w:.*rdtimeh\\.w.*\\.size test_rdtimeh_w" 1 } } */, /* { dg-final { scan-assembler-times "test_rdtimel_w:.*rdtimel\\.w.*\\.size test_rdtimel_w" 1 } } */, /* { dg-final { scan-assembler-times "test_movfcsr2gr:.*movfcsr2gr.*\\.size test_movfcsr2gr" 1 { target { loongarch64*-*-* } } } } */, /* { dg-final { scan-assembler-times "test_movgr2fcsr:.*movgr2fcsr.*\\.size test_movgr2fcsr" 1 { target { loongarch64*-*-* } } } } */, /* { dg-final { scan-assembler-times "test_cacop_d:.*cacop.*\\.size test_cacop_d" 1 { target { loongarch64*-*-* } } } } */, and 31 more.
