# Research: sources/bpf-next/drivers/char/ipmi/ipmi_powernv.c

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_powernv.c`
- **Purpose:** OPAL/PowerNV IPMI SMI backend that adapts the generic IPMI message handler to firmware calls `opal_ipmi_send()` and `opal_ipmi_recv()`.
- **Important symbols/config:** `struct ipmi_smi_powernv` stores OPAL interface ID, one outstanding `cur_msg`, a shared `opal_msg` buffer, IRQ, and `msg_lock`. Handler table `ipmi_powernv_smi_handlers` wires the backend into the generic layer.
- **Dependencies:** Depends on device tree properties (`ibm,ipmi-interface-id`, `interrupts`), OPAL firmware interfaces, Linux IRQ APIs, and exported `ipmi_register_smi()`/`ipmi_unregister_smi()`.
- **Integration role:** Implements a minimal single-request transport. `sender()` refuses concurrency with `IPMI_NODE_BUSY_ERR`; completion comes from IRQ or `poll()`, then gets reinjected upward with `ipmi_smi_msg_received()`.
- **Risks:** Backend assumes exactly one in-flight request; any higher-layer expectation of deeper queueing is pushed back via busy errors. `probe()` mixes `devm_*` allocation with manual frees, and `request_irq(..., IRQ_TYPE_LEVEL_HIGH, ...)` uses a trigger flag in the IRQ flags slot, which is unusual and worth checking against the platform’s expectations.
- **Study notes:** Receive path validation is shallow: it checks size and OPAL message version, then copies directly into the generic response buffer. Event support and run-to-completion hooks are stubs.
