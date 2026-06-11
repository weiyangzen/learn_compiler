# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-ci.c

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-ci.c`
Purpose: Conditional Access (CI) support for ddbridge ports, covering three hardware models: internal Octopus CI, DuoFlex/CI Bridge XO2-attached CI, and Sony CXD2099-based external CI.

Important symbols/configuration: low-level internal-CI ops `wait_ci_ready()`, `read_attribute_mem()`, `write_attribute_mem()`, `read_cam_control()`, `write_cam_control()`, `slot_reset()/shutdown()/ts_enable()/poll_slot_status()` and template `en_templ`; XO2/I2C variants `*_xo2` plus `write_creg()` and `en_xo2_templ`; Sony attach path via `cxd_cfgtmpl` and `ci_cxd2099_attach()`; top-level `ddb_ci_attach()` / `ddb_ci_detach()`.

Dependencies: ddbridge core/regs/IO/I2C helpers, DVB CA EN50221 API, optional `cxd2099` module, port topology/types from `ddbridge.h`.

Integration role: instantiates `struct dvb_ca_en50221` implementations per CI-capable port, either by direct register access, indirect I2C FPGA register access, or probing an external CAM controller IC.

Risks: polling loops use small fixed retry counts and return `-1` on timeout; XO2 control register state is maintained in `port->creg`, so concurrent misuse could corrupt state; `ddb_ci_attach()` assumes `port->dvb[0].adap` is ready before CI init.

Study notes: there are effectively three backends sharing one DVB CA interface. `port->en_freedata` decides whether detach frees `port->en->data` or leaves lifecycle to the external module path.
