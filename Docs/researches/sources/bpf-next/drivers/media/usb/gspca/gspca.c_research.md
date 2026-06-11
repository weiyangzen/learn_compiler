# Research: sources/bpf-next/drivers/media/usb/gspca/gspca.c

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/gspca.c`
- Purpose: Main GSPCA framework: device probe/registration, V4L2 ioctl plumbing, vb2 queueing, USB URB lifecycle, frame assembly, input button support, and PM suspend/resume.
- Important symbols: `gspca_dev_probe{,2}` allocate/register a `gspca_dev` and invoke subdriver hooks; `gspca_init_transfer` negotiates endpoints/altsettings, creates URBs, calls subdriver `start`, and submits transfers; `gspca_frame_add` is the core frame builder around `FIRST/INTER/LAST/DISCARD_PACKET`; `fill_frame`, `isoc_irq`, `bulk_irq` dispatch packets to subdriver `pkt_scan`; `gspca_stream_off` handles orderly stop.
- Dependencies/integration: All subdrivers in this subset depend on the `sd_desc` contract and exported symbols like `gspca_dev_probe`, `gspca_disconnect`, `gspca_frame_add`, `gspca_suspend`, `gspca_resume`.
- Risks: Complex concurrency around `usb_lock`, queue state, URB callbacks, and worker-based subdrivers; some subdrivers bypass normal URB flow (`bulk_nurbs == 0`, `no_urb_create`), so framework assumptions vary; endpoint bandwidth selection is heuristic.
- Study notes: The ABI surface for subdrivers is effectively `struct sd_desc` plus `struct gspca_dev`; this file is the place to understand streaming state transitions and control setup order.
