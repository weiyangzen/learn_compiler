# Research: sources/bpf-next/include/linux/stm.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stm.h`
- Purpose / key symbols / deps: System Trace Module infrastructure API. Defines STP packet types/flags, source types, device/source descriptor structs (`stm_data`, `stm_source_data`), and registration/write functions. Depends on the device model and module ownership.
- Integration / risks / study notes: the key contract is callback-driven packet emission with strict return rules documented in comments, plus source/device linking. Risks are unsupported packet/flag combinations returning `-ENOTSUPP`, channel/master allocation policy complexity, and the distinction between software-visible master numbering and hardware override.
