# Research: sources/bpf-next/arch/arm64/include/asm/rsi_cmds.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/rsi_cmds.h`
Purpose: inline SMC wrappers for specific RSI calls. It defines `enum ripas`, version/config/state getters, `rsi_set_addr_range_state()`, and attestation-token init/continue helpers with explicit challenge-size validation. Integration: concrete call layer over `rsi_smc.h`; risk is ABI rigidity and the comment requirement that attestation init/continue run on the same CPU.
