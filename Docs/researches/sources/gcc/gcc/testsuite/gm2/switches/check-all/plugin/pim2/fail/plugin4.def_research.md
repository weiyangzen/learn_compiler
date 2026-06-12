# Research: sources/gcc/gcc/testsuite/gm2/switches/check-all/plugin/pim2/fail/plugin4.def

## Purpose
This definition module is a negative GNU Modula-2 plugin test input for the `check-all` PIM2 path. It declares a tiny exported procedure under the `(*!m2pim+gm2*)` mode marker so the driver can verify that plugin checking rejects or diagnoses the surrounding test case correctly.

## Important APIs/Data Structures
- Module name `plugin4`.
- Single exported procedure declaration `bar`.
- The source annotation `(*!m2pim+gm2*)` ties the file to PIM plus GNU Modula-2 mode handling.

## Control Flow
- There is no executable flow in the module itself.
- The compiler/plugin pipeline parses the module header, processes the mode annotation, registers the exported procedure symbol, and then the larger negative testcase decides whether compilation should fail.
- In the `check-all` harness, this `.def` is only one dependency in a failure-oriented plugin scenario.

## Dependencies
- Depends on the GNU Modula-2 front end and its plugin-aware `check-all` test harness.
- No imported modules; the file is intentionally minimal.

## Integration Points
- Used as a symbol-export surface for the neighboring failing testcase in `switches/check-all/plugin/pim2/fail`.
- The plugin or driver likely compares declarations across companion modules or checks overflow/plugin behavior, so the exact procedure name matters.

## Risks
- Because the file is intentionally tiny, almost all meaning comes from the harness context; reading it in isolation can be misleading.
- The mode annotation is easy to overlook, but it is likely the key part under test.
- Any rename of the exported procedure would break the companion failing testcase contract.

## Test/Build Signals
- Directory `plugin/pim2/fail` marks this as an expected-failure input.
- The comment banner explicitly identifies it as a `export function and overflow test` case, so success means the compiler rejects or flags the wider scenario, not that this file compiles standalone.
