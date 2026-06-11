# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/Makefile

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/Makefile`
- Purpose: build file for the shared Fungible core module.
- Important symbols/config: `funcore.o` is linked from `fun_dev.o` and `fun_queue.o`.
- Dependencies/integration: this is the reusable lower layer consumed by `funeth`.
- Risks/study notes: confirms the core is intentionally split into device/control and queue/ring code.
