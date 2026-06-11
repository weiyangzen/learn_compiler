# Research: sources/bpf-next/tools/testing/selftests/net/ioam6.sh

Source group: `group-004646-afe0061f8e4d`
Grouped report: `Docs/researches/groups/group-004646-afe0061f8e4d_research.md`

## `sources/bpf-next/tools/testing/selftests/net/ioam6.sh`
- Purpose: large shell harness for IPv6 IOAM selftests, covering local configuration validation plus output-node and transit-node packet behavior.
- Important symbols/configuration:
  - Static `ALPHA` and `BETA` arrays encode expected IOAM identities, namespace data, schema IDs, and schema payload; comments warn they must stay synchronized with `ioam6_parser.c`.
  - Test groups: `TESTS_LOCAL`, `TESTS_OUTPUT`, `TESTS_INPUT`.
  - `setup()` builds a 3-namespace topology: Alpha (encapsulator), Beta (transit), Gamma (receiver/parser).
  - `run_test()` launches `./ioam6_parser` in Gamma, then emits `ping6` from Alpha.
  - `bit2type`/`bit2size` model trace-type bit encodings and expected byte costs.
- Dependencies/integration:
  - Sources `lib.sh`; visible code uses helpers such as `setup_ns`, `cleanup_ns`, and kselftest status vars.
  - Requires `ip` with `ioam` subcommands and a kernel/iproute2 that support `encap ioam6`.
  - Uses `ip6_tunnel` availability probing to decide whether encap-mode tests can run.
- Integration role:
  - Shell side programs sysctls, namespaces, routes, and trace options; semantic packet validation is delegated to `ioam6_parser.c`.
- Risks/notes:
  - The script intentionally mutates live route entries repeatedly; cleanup/restore of route state is critical and mostly done inline after each test.
  - Some tests depend on exact `ip` command failure modes for validation.
  - Study the distinction between OUTPUT tests (Alpha inserts) and INPUT tests (Beta appends/handles overflow/disable cases).
