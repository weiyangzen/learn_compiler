# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/aarch64-json-tunings/enum-2.c

## Purpose
This C file is the driver half of an AArch64 JSON tuning-model test. It feeds a specific JSON file to `-muser-provided-CPU`, triggers GCC to parse or dump that model, and uses DejaGnu checks to validate the compiler-side interpretation.

## Important APIs/Data Structures
Named functions visible in the file include main. The effective API is GCC’s `-muser-provided-CPU=<json>` option together with `-fdump-tuning-model=<file>`, `dg-warning`, and `scan-file` checks.

## Control Flow
Runtime flow is intentionally empty or reduced to `main () {}`. The real control flow happens inside GCC: the command-line option points the compiler at the companion JSON file, the tuning-model parser builds internal structures, and the test inspects diagnostics or the dumped normalized JSON.

## Dependencies
The test is coupled to the sibling JSON fixture `sources/gcc/gcc/testsuite/gcc.target/aarch64/aarch64-json-tunings/enum-2.json` through `-muser-provided-CPU` command-line injection.

## Integration Points
This file is a harness driver for the target tuning parser: command-line options feed in the companion JSON, optional warnings are matched, and dumped normalized JSON is scanned for preserved or rejected fields. Observed harness directives include dg-do compile , dg-additional-options "-fdiagnostics-show-caret -fdiagnostics-show-line-numbers" , dg-regexp ".*gcc.target/aarch64/aarch64-json-tunings/enum-2.json: In JSON value '/tune_params/autoprefetcher_model'" , dg-regexp ".*gcc.target/aarch64/aarch64-json-tunings/enum-2.json:3:29: warning: autoprefetcher_model not recognized, defaulting to 'AUTOPREFETCHER_OFF'" , dg-regexp ".*gcc.target/aarch64/aarch64-json-tunings/enum-2.json: In JSON value '/tune_params/ldp_policy_model'" , dg-regexp ".*gcc.target/aarch64/aarch64-json-tunings/enum-2.json:4:25: warning: ldp_policy_model not recognized, defaulting to 'AARCH64_LDP_STP_POLICY_DEFAULT'" .

## Risks
The test is sensitive to diagnostic wording and to the exact serialization used by `-fdump-tuning-model`, so backend JSON schema churn can produce noisy failures.

## Test/Build Signals
Primary harness action: dg-do compile . Notable build options: dg-additional-options "-fdiagnostics-show-caret -fdiagnostics-show-line-numbers" .
