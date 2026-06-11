# Research: sources/bpf-next/sound/firewire/dice/dice-extension.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-extension.c`
Purpose: parser for TCAT extension application space to obtain detailed per-rate stream formats.

Important symbols/configuration: extension-space offsets, `read_stream_entries()`, `detect_stream_formats()`, and `snd_dice_detect_extension_formats()`. Dependencies/integration: first-choice format detection path for extension-capable devices; fills `tx_pcm_chs/rx_pcm_chs` and MIDI caches. Risks/study notes: it intentionally rejects duplicated pointer offsets as malformed and falls back to limited functionality; base-offset math is protocol-specific and easy to misread.
