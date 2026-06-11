# Research: sources/bpf-next/sound/hda/common/proc.c

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/proc.c`
Implements the read-only procfs diagnostic dump for each codec, exposing topology, caps, power state, GPIO, pin config, connection lists, PCM caps, processing coefficients, and more.

Important symbols and output helpers:
- `print_codec_info()` is the top-level dump generator; it powers up the codec, prints core identity, walks AFG child nodes, and emits per-widget diagnostics.
- Helpers decode most key HDA concepts: `print_amp_caps()`, `print_amp_vals()`, `print_pin_caps()`, `print_pin_ctls()`, `print_audio_io()`, `print_digital_conv()`, `print_power_state()`, `print_conn_list()`, and `print_gpio()`.
- DP MST-specific inspection is handled by `print_device_list()` and `print_dpmst_connections()`.
- Processing-coefficient dumping is controlled by module parameter `dump_coef`; `can_dump_coef()` also consults `codec->dump_coef`.
- `snd_hda_codec_proc_new()` registers `codec#<addr>` proc entries.

Dependencies and integration:
- Uses many low-level verb reads directly plus helper APIs from `hda_local.h`.
- Consumes codec-side caches like `codec->mixers`, `codec->nids`, `codec->pcm_list_head`, and connection cache comparisons via `snd_hda_get_conn_list()`.

Risks and study notes:
- Coefficient dumping is explicitly racy because it temporarily changes the codec coefficient index without external serialization.
- This is diagnostic code, but it exercises live hardware heavily; output meaning often mirrors the same helper logic used elsewhere in the subsystem.
- Good file for studying how HDA capabilities, pin defaults, and widget relations are interpreted in practice.
