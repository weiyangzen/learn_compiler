# Research: sources/bpf-next/sound/soc/stm/stm32_sai_sub.c

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_sai_sub.c`
Purpose: ALSA SoC driver for one STM32 SAI sub-block (A or B), covering PCM playback/capture, optional S/PDIF transmit mode, clocking, DAI format configuration, DMA hookup, IRQ handling, and device-tree parsing.

Important symbols/configuration: `struct stm32_sai_sub_data` is the central runtime state, combining regmap, DMA config, clock handles, sync mode, slot/frame settings, IEC958 state, and clock-rate callbacks. Two `regmap_config`s split F4 vs H7/PDM register reach. The driver exposes DAI ops through `stm32_sai_pcm_dai_ops`/`ops2`, supports a registered MCLK provider via `stm32_sai_add_mclk_provider()`, and implements S/PDIF framing in `stm32_sai_pcm_process_spdif()` by rewriting DMA buffer samples with channel-status bits.

Dependencies: ALSA SoC core, DMAEngine PCM, common clock framework, regmap, OF/device-tree, PM runtime, and the shared definitions in `stm32_sai.h`. It depends on parent `stm32_sai_data` for bus clock, IRQ, capability flags, and cross-instance sync setup.

Integration role: this is the operational half of the STM32 SAI stack. It binds subnodes like `st,stm32-sai-sub-a/b`, registers PCM DMA and a CPU DAI, negotiates clocking with the parent SAI clock tree, and optionally exports/consumes an MCLK provider for machine drivers or external codecs.

Risks: clocking is the hardest path. `stm32_sai_set_parent_rate()` uses exclusive clock-rate ownership and accuracy heuristics; conflicts between shared sub-blocks can surface as `-EBUSY`. Several config writes intentionally ignore return values in helper paths, so transient bus-clock/register failures may be underreported. Sync/provider parsing is subtle and version-gated, especially for external sync not supported on F4. S/PDIF mode is playback-only and constrained to 32-bit PCM samples.

Study notes: read this in four passes: register access wrappers, clock tree logic, DAI format/slot/frame setup, then probe/OF parsing. The manual `clk_enable()` around regmap operations is important: the comment explicitly says the driver avoids regmap-managed clocking to prevent circular locking with the MCLK provider.
