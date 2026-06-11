# Research: sources/bpf-next/drivers/reset/amlogic/reset-meson-audio-arb.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/amlogic/reset-meson-audio-arb.c`
Purpose: Reset controller for the Amlogic A113/AXG/SM1 audio memory arbiter block.

Important symbols/configuration: `struct meson_audio_arb_data` owns the register window, gate clock, reset bit table, and `reset_controller_dev`; `axg_audio_arb_reset_bits[]` and `sm1_audio_arb_reset_bits[]` map DT reset IDs to hardware bit positions; `ARB_GENERAL_BIT` is enabled at probe to turn on the arbiter globally.

Dependencies/integration: Platform driver matched by OF compatible; depends on a block clock being enabled and uses raw MMIO plus a spinlock for register updates; registers through `devm_reset_controller_register()`.

Risks/study notes: The driver assumes `id` indexes valid entries in the reset-bit table and does not add explicit bounds checks beyond `nr_resets`. Removal writes `0` to disable all access, so consumers must tolerate a hard shutdown on unbind.
