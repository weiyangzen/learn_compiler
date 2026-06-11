# Research: sources/bpf-next/sound/soc/loongson/loongson1_ac97.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson1_ac97.c`
Purpose: Loongson-1 AC97 controller driver with direct AC97 bus ops and DMAengine-backed PCM.

Important symbols/configuration: register/bit definitions for controller, global `ls1x_ac97`, AC97 bus callbacks `ls1x_ac97_reset/write/read/init`, DAI callbacks `ls1x_ac97_hw_params()` and `ls1x_ac97_dai_probe()`, plus suspend/resume hooks. Probe maps controller registers and TX/RX DMA resources, registers DMAengine PCM and the DAI, then installs AC97 ops via `snd_soc_set_ac97_ops()`.

Dependencies/integration: uses regmap for controller access, DMA resource mapping for data engines, ALSA AC97 bus APIs, and a platform-device DT match `loongson,ls1b-ac97`. The controller is globally singleton in this implementation.

Risks/study notes: the global `ls1x_ac97` pointer makes the driver effectively single-instance and couples AC97 bus ops to the most recently probed device. Probe logs errors from registration but still continues in places because return values from `dev_err_probe()` are not returned immediately. `ls1x_ac97_read()` returns `ret` on timeout even though the function type is `unsigned short`, so negative errors get truncated.
