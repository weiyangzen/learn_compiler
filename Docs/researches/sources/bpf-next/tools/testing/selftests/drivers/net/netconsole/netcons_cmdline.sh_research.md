# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_cmdline.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_cmdline.sh`
- Purpose: tests netconsole module configuration via `modprobe netconsole "<cmdline>"` rather than dynamic configfs setup.
- Important symbols/config: iterates `BINDMODE` over `ifname` and `mac`; uses `create_cmdline_str()` from the helper lib and exposes received data in `/tmp/${TARGET}-${BINDMODE}`.
- Integration role: validates init-time/cmdline parsing and runtime message delivery for command-line-configured targets.
- Dependencies: `lib_netcons.sh`, `modprobe`, `rmmod`, `socat`.
- Risks: commented-out dependency check suggests this script may rely on environment being prevalidated elsewhere; unloading/reloading `netconsole` is disruptive.
- Study notes: complements `netcons_basic.sh` by covering a separate kernel configuration path (`init_netconsole()` flow).
