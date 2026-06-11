# Research: sources/bpf-next/drivers/media/pci/cx23885/altera-ci.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/altera-ci.c`
- Purpose: implements NetUP FPGA-based Common Interface support plus hardware PID filtering for cx23885-based DVB cards.
- Important symbols: `struct fpga_internal` shares FPGA state between up to two CIs and two PID filters; inode-style global list management via `find_inode()`/`append_internal()`/`remove_inode()`; CAM access path `altera_ci_op_cam()`; workqueue IRQ/status handling in `netup_read_ci_status()` and `altera_ci_irq()`; PID filter interception in `altera_pid_feed_control()` and `altera_toggle_fullts_streaming()`; public entry points `altera_ci_init()`, `altera_ci_release()`, and `altera_ci_tuner_reset()`.
- Dependencies: `dvb_ca_en50221`, `dvb_demux`, workqueues, mutexes, module params, and a board-provided `fpga_rw()` callback supplied through `struct altera_ci_config`.
- Integration role: this is an external CI helper module used by specific cx23885 boards. It multiplexes FPGA register access, exports CAM operations to DVB CA core, and hijacks demux feed callbacks to push PID filtering into hardware.
- Risks: shared global linked-list lifetime is subtle; release paths can free `internal` from CI and filter sides; error handling in `altera_hw_filt_init()`/`altera_ci_init()` can free `inter` after partial insertion; feed interception assumes `find_dinode()` always succeeds; slot numbering is 1-based at API edges but stored as 0-based internally.
- Study notes: understand the design as “one FPGA, up to two CI slots, up to two demux PID filter hooks”. The mutex only protects register transactions, not global list lifetime.
