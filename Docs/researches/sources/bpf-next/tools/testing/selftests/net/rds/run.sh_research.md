# Research: sources/bpf-next/tools/testing/selftests/net/rds/run.sh

Source group: `group-004652-9897665beafc`
Grouped report: `Docs/researches/groups/group-004652-9897665beafc_research.md`

## `sources/bpf-next/tools/testing/selftests/net/rds/run.sh`
- Purpose and role: top-level RDS test runner that validates environment/config, invokes the Python workload under `strace`, captures `dmesg`, and optionally exports gcov coverage.
- Important symbols and dependencies: build-tree discovery via generated `include.sh`, config validation helpers (`check_conf_enabled`, `check_conf_disabled`, `check_gcov_conf`), tool checks (`strace`, `tcpdump`, `python3`, `gcov`), runtime knobs (`LOG_DIR`, `PLOSS`, `PCORRUPT`, `PDUP`), and coverage export from `/sys/kernel/debug/gcov`.
- Risks and study notes: tightly coupled to a full kernel source/build tree, matching `gcov`/`gcc` versions, and root-accessible debugfs gcov state. It is as much an environment harness as a test.
