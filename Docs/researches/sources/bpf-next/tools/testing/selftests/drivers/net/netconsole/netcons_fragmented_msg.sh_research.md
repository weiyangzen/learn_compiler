# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_fragmented_msg.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netconsole/netcons_fragmented_msg.sh`
- Purpose: validates netconsole message fragmentation/reassembly and preservation of userdata across fragments, with and without release-appending.
- Important symbols/config: large `USERDATA_VALUE`, generated long `MSG`, header parsing via `header_to_regex()` and `extract_msg()`.
- Integration role: receives the raw concatenated fragments, strips repeated netconsole headers, and checks that reconstructed body contains both message and userdata.
- Dependencies: `lib_netcons.sh`, `sed`, `grep`, `socat`, dynamic netconsole target.
- Risks: parsing assumes header syntax and delimiter layout stay stable; regexp construction is shell/sed fragile; test comments note exactly two headers in the captured sample path.
- Study notes: best place here to study wire-format expectations rather than only transport success.
