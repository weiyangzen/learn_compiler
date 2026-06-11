# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c

Source group: `group-001448-d09fea3756f6`
Grouped report: `Docs/researches/groups/group-001448-d09fea3756f6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
Purpose: DCN2.0 hardware backend for the generic DMUB service. It instantiates `dmub_srv_dcn20_regs` and implements framebuffer address translation, reset/reset-release, backdoor firmware load, command-window/mailbox/outbox setup, GPINT access, boot-option setup, and diagnostic capture. Dependencies are `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn20.h`, ASIC offset/mask headers, and the register access macros; integration-wise this is the concrete `hw_funcs` implementation for a DCN2.0-class device. Risks/study notes: `dmub_dcn20_use_cached_inbox()` gates behavior on a firmware-version range, reset uses polling loops with no `udelay()`, CW4 programming switches between two address models, and `dmub_dcn20_get_diagnostic_data()` is a good map of which registers matter operationally.
