# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/rv_ppsmc.h

Source group: `group-001592-4277573ad9c5`
Grouped report: `Docs/researches/groups/group-001592-4277573ad9c5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/inc/rv_ppsmc.h`
- Purpose: Raven SMC message/result ID definitions for driver-to-firmware communication.
- Important symbols: `PPSMC_Result_*`, `PPSMC_MSG_*`, `PPSMC_Message_Count`, and the typedefs `PPSMC_Result` / `PPSMC_Msg`.
- Dependencies: none inside the file, but consumers must pair these IDs with SMU mailbox transport code.
- Integration role: this is a message ABI header. Driver code uses these numeric constants when issuing commands such as clock limits, power-gating, table transfers, resets, and state queries.
- Risks: message IDs are firmware ABI and must remain exact; `PPSMC_Msg` is `int` while result is `uint16_t`, so transport code must avoid sign/width mistakes.
