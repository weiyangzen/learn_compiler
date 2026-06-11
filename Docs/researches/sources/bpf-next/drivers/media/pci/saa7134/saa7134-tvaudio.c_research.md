# Research: sources/bpf-next/drivers/media/pci/saa7134/saa7134-tvaudio.c

Source group: `group-002172-c2650d4de884`
Grouped report: `Docs/researches/groups/group-002172-c2650d4de884_research.md`

## `sources/bpf-next/drivers/media/pci/saa7134/saa7134-tvaudio.c`
- Purpose: analog TV-audio control, carrier scanning, stereo/lang selection, mute routing, and I2S enablement for encoder-equipped boards.
- Important symbols/config: debug/clock module params, `mainscan[]` and `tvaudio[]` carrier tables, `tvaudio_setmode()`, `tvaudio_thread()` for SAA7134, DSP helpers plus `tvaudio_thread_ddep()` for SAA7133/7135, and public helpers like `saa7134_tvaudio_setmute()` and `saa7134_enable_i2s()`.
- Dependencies: audio/MMIO registers, kthreads with freezer support, board audio clock data, current input/tvnorm/tuner state, and empress/go7007 I2S consumers.
- Integration role: core late-init starts the appropriate audio thread, resume replays audio setup, and input changes call back into `saa7134_tvaudio_setinput()`/`do_scan()` to rescan carriers or retarget muxes.
- Risks: carrier detection is heuristic and sleep-heavy; global module params affect all devices; some error paths only log failures (`kernel_thread() failed`, DSP wait timeouts) without strong recovery.
- Study notes: there are effectively two implementations: direct register control for SAA7134 and DSP-routed control for SAA7133/7135; the mute path also drives external GPIO muxes, so audio and board-routing logic are coupled.
