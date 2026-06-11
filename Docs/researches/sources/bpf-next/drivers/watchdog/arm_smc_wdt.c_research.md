# Research: sources/bpf-next/drivers/watchdog/arm_smc_wdt.c

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/arm_smc_wdt.c`
- Purpose: watchdog frontend where the real watchdog is implemented behind ARM Secure Monitor Calls.
- Important symbols/config: SMC call numbers `SMCWD_*`, default function ID from DT property `arm,smc-id` or fallback `0x82003D06`, module params `timeout` and `nowayout`.
- Call layer: `smcwd_call` marshals requests via `arm_smccc_smc` and translates PSCI-style return codes into Linux errors. `SMCWD_INIT` returns min/max/current timeout in result registers.
- Dependencies/integration: DT-compatible `"arm,smc-wdt"`, watchdog core registration, optional `get_timeleft` support selected dynamically based on whether `SMCWD_GET_TIMELEFT` succeeds or returns `-ENODATA`.
- Risks: driver behavior depends entirely on firmware ABI correctness. `smcwd_get_timeleft` ignores `smcwd_call`’s return value and instead interprets `res.a0`, so error handling is firmware-contract-sensitive. No MMIO or local enforcement exists if firmware lies.
- Study notes: this is a clean example of a “transport-only” watchdog driver where state and policy mostly live in EL3/firmware.
