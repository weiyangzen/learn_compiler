# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-ahb-audio.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-ahb-audio.c`
Purpose: ALSA PCM driver for the DesignWare HDMI AHB DMA audio interface, aimed at classic DW HDMI blocks such as i.MX6.

Important symbols/configuration:
- Register/bit enum covers DMA config/start/stop, interrupt mute/status, thresholds, and address registers.
- `struct snd_dw_hdmi`: ALSA card/PCM state, hardware callback data, DMA buffer bookkeeping, reformatter function, precomputed IEC channel-status bits.
- Reformatters:
  - `dw_hdmi_reformat_iec958()` repacks IEC958 subframes into hardware layout.
  - `dw_hdmi_reformat_s24()` synthesizes IEC status/parity for raw 24-bit PCM.
  - `dw_hdmi_create_cs()` builds 192-frame IEC channel-status table.
- DMA control:
  - `dw_hdmi_start_dma()` reformats a period into preallocated DMA buffer, arms start/stop addresses, unmasks DONE interrupt, starts DMA.
  - `snd_dw_hdmi_irq()` handles period completion and chains the next DMA period.
- ALSA ops: open/close/hw_params/hw_free/prepare/trigger/pointer/page.
- Probe logic validates HDMI revision (`0x0a` or `0x1a`), creates ALSA card/PCM, and preallocates DMA pages.

Dependencies/integration:
- Depends on `struct dw_hdmi_audio_data` from `dw-hdmi-audio.h`; parent DW HDMI core provides MMIO base, IRQ, HDMI handle, and ELD callback.
- Integrates with ALSA PCM directly, not `hdmi-codec`.
- Uses DW HDMI exported helpers like `dw_hdmi_set_sample_rate()`, `dw_hdmi_audio_enable()`, channel allocation/count setters.

Risks:
- Pointer reporting is approximate by design; exact hardware address reads are avoided because 32-bit DMA position is not safely readable via 8-bit accesses.
- CPU-side reformatting is mandatory per period; throughput and latency depend on period sizing.
- Suspend/resume support is compiled out unless `IS_NOT_BROKEN`, reflecting incomplete tested PM behavior.

Study notes:
- The split between user-visible runtime buffer and hardware DMA buffer is deliberate: hardware expects packed HDMI frames, not raw ALSA format.
- Revision-specific threshold tuning is board/IP-version sensitive.
