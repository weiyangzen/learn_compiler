# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/aldebaran_ppsmc.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/aldebaran_ppsmc.h`
- Minimal Aldebaran PMFW command ABI header: it publishes numeric SMU response codes, message IDs, reset-type constants, and the `GFXOFF_ERROR_e` enum used when talking to Aldebaran firmware mailboxes.
- The important symbols are the `PPSMC_MSG_*` constants such as `SetDriverDramAddr*`, `TransferTable*`, `SetPptLimit`, `PrepareMp1ForUnload`, `GfxDriverResetRecovery`, STB-to-DRAM logging messages, and `HeavySBR`; these numbers are the firmware ABI, not just local enums.
- Dependencies are intentionally light; this header is meant to be consumed by ASIC-specific SMU backend code that maps generic `smu_message_type` operations onto these exact firmware message values.
- Integration role is low-level protocol definition beneath the generic `smu_msg_ctl`/`pptable_funcs` layer seen in `amdgpu_smu.c`; generic flows such as table upload, reset, GFXOFF control, DRAM log/STB setup, and bad-page reporting ultimately depend on these message numbers being correct.
- Main risk is strict ABI sensitivity: comments already note retired/reset-related commands in specific firmware revisions, so changing values or assuming cross-ASIC compatibility would break mailbox communication.
