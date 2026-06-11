# Research: sources/bpf-next/sound/firewire/dice/dice-stream.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-stream.c`
Purpose: DICE stream/rate-mode logic, resource reservation, device register programming, start/stop/update, and fallback current-format detection.

Important symbols/configuration: `snd_dice_rates`, `snd_dice_stream_get_rate_mode()`, `select_clock()`, `keep_resources()` with “dual wire” handling, `snd_dice_stream_{reserve,start,stop,init,destroy,update}_duplex()`, and `snd_dice_stream_detect_current_formats()`. Dependencies/integration: central orchestrator over transaction layer, FW iso resources, AMDTP AM824, ALSA period sizing, and model-populated channel caches. Risks/study notes: this is the main quirk-heavy file; high-rate channel doubling, clock-accept completion timing, bus-reset generation updates, and register-size re-reads after clock changes are all critical.
