# Research: sources/bcc/examples/usdt_sample/usdt_sample.sh

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/usdt_sample/usdt_sample.sh`
Purpose: orchestration script for building the USDT sample with GCC and Clang, listing probe metadata, starting the sample app, and exercising multiple BCC tracing scripts against both FOLLY and SDT probes. It doubles as executable documentation.

Important symbols/configuration: creates separate `build_gcc` and `build_clang` trees, calls `tools/tplist.py` and `readelf -n`, launches `usdt_sample_app1` with fixed arguments, then runs `argdist.py`, `latency.py`, `lat_dist.py`, and `lat_avg.py` with and without `-s`. It repeatedly kills tracer processes with `pkill -f "\\-p.${pid}"`.

Dependencies/integration/risk/study notes: depends on a broad external toolchain (`cmake`, `gcc`/`clang`, `dtrace`, BCC tools, sudo/root privileges). The `pkill -f` patterns and unconditional `rm -rf` make it operationally convenient but sloppy for shared environments.
