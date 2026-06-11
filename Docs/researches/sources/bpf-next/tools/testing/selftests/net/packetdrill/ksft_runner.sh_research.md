# Research: sources/bpf-next/tools/testing/selftests/net/packetdrill/ksft_runner.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/packetdrill/ksft_runner.sh`
Purpose: kselftest wrapper that runs one `.pkt` script across supported IP modes using packetdrill inside an isolated network namespace. Important symbols are the `ip_args` map for `ipv4`, `ipv6`, and `ipv4-mapped-ipv6`, slow-machine handling via `KSFT_MACHINE_SLOW` and widened tolerance, and the per-IP-version ktap pass/fail loop. Dependencies are `packetdrill`, `unshare`, and `ktap_helpers.sh`; risks/study notes: it infers allowed IP modes from `--ip_version=` lines inside the test script and rejects multiple/unsupported declarations, so script metadata format is part of the ABI here.
