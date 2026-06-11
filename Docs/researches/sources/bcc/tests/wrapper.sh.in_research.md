# Research: sources/bcc/tests/wrapper.sh.in

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/wrapper.sh.in`
- Purpose: CMake-templated shell wrapper that runs tests in either a plain process, with `sudo`, or inside a dedicated network namespace.
- Important symbols/configuration: templated `PYTHONPATH` and `LD_LIBRARY_PATH`; `ns_run`, `sudo_run`, `simple_run`; namespace setup creates a veth pair and configures `eth0`/`172.16.1.2`.
- Dependencies: `sudo`, `ip`, `ethtool`, environment variables from the build tree.
- Integration role: provides the infrastructure required by networked tests such as `test_stat1.py` and `test_xlate1.py`.
- Risks: requires privilege; cleanup relies on shell traps. Namespace interface/IP assumptions are hardcoded.
- Study notes: this script explains why many tests assume an `eth0` device and `172.16.1.x` peer.
