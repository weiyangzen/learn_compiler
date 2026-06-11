# Research: sources/bpf-next/drivers/staging/media/imx/imx-ic-prpencvf.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-ic-prpencvf.c`
Complex IC encode/viewfinder capture subdevice: it owns an attached capture video device, handles format negotiation with rotation-aware alignment, manages IPU IC/IDMAC resources, double-buffered vb2 delivery, underrun buffers, EOF/NFB4EOF IRQs, timeout recovery, and rotation/flip controls. Dependencies are heavy on IPU/IDMAC APIs, IMX media capture helpers, V4L2 controls, timers, completions, and DMA-contig; integration role is the actual frame-producing processing node behind PRPENC/PRPVF. Study notes: trace `prp_start()/prp_stop()`, `prp_setup_{rotation,norotation}()`, and `prp_vb2_buf_done()` together; risks are intricate start/stop cleanup paths, rotation-dependent geometry changes, and fatal EOF timeout behavior that requires a stream restart.
