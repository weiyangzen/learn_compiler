# Research: sources/bpf-next/sound/soc/codecs/cros_ec_codec.c

Source group: `group-004274-7ac02a08c3a5`
Grouped report: `Docs/researches/groups/group-004274-7ac02a08c3a5_research.md`

## `sources/bpf-next/sound/soc/codecs/cros_ec_codec.c`
- Purpose: ChromeOS EC-backed codec driver that sends host commands to the embedded controller for DMIC gain, I2S RX capture, and Wake-on-Voice audio/model handling.
- Important symbols/configuration: `struct cros_ec_codec_priv` holds EC capability bits, SHM mappings, WoV ring-buffer state, notifier/work items, and I2S settings; `send_ec_host_command()` is the central EC RPC helper; DMIC controls use custom get/put handlers; I2S RX is configured by `i2s_rx_hw_params()`, `i2s_rx_set_fmt()`, and a DAPM power event; WoV includes SHM mapping (`wov_map_shm()`), queue management, delayed copy work, enable control, and hotword model upload via SHA-256 digest.
- Dependencies: ChromeOS EC protocol headers/host commands, OF/ACPI probing, reserved memory/ioremap for shared memory, ALSA SoC component/DAI/DAPM APIs, delayed work/notifier infrastructure, and crypto SHA-256.
- Integration role: platform probe queries EC capabilities, optionally maps EC/AP SHM, resets EC I2S RX, then registers two components on one device: an `EC Codec I2S RX` capture interface and a `Wake on Voice` capture/control interface. `dmic_probe()` is reused so gain control appears where supported.
- Risks: `dmic_controls[]` is static and its `soc_mixer_control.max` is mutated at runtime, so multiple devices with different EC gain ranges would share global control metadata; `wov_map_shm()`’s SYSTEM_RAM path depends on reserved memory being pre-described and large enough; `wov_read_audio()` loops while `remain >= 0`, causing one extra poll iteration after exact exhaustion; host-command response sizing is trusted once transfer succeeds.
- Study notes: capability bits gate most behavior, so read platform probe first, then the I2S path, then the much larger WoV path. The SHM vs non-SHM WoV split is the core architectural branch.
