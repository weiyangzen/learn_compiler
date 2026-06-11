# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-fec.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/ethtool-fec.sh`
- Purpose: validates Forward Error Correction configuration/reporting, JSON output, case-insensitive CLI parsing, multi-bit configurations, and error injection.
- Important symbols/config: derives the current “Configured” line prefix to tolerate ethtool CLI wording changes; uses debugfs `ethtool/get_err` and `set_err`.
- Integration role: confirms netdevsim FEC settings round-trip through both text and JSON ethtool interfaces and that invalid modes fail.
- Dependencies: `ethtool-common.sh`, `ethtool`, `jq`, debugfs.
- Risks: heavily coupled to ethtool text formatting; JSON path assumptions depend on ethtool version.
- Study notes: useful example of adapting a selftest to userspace wording churn while still checking semantics.
