# Research: sources/bpf-next/drivers/gnss/sirf.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/sirf.c`
Purpose: SiRFstar serdev GNSS driver with custom power-state management using regulators, optional `on_off` and `wakeup` GPIOs, IRQ-driven wake detection, and runtime/system PM.

Important symbols: `struct sirf_data` tracks serdev/GNSS objects, regulators, GPIOs, IRQ, open state, serial open count, and power waitqueue. `sirf_set_active()` pulses `on_off` and waits for state transitions using either the wakeup GPIO or heuristics based on received data (`SIRF_REPORT_CYCLE`); `sirf_runtime_suspend()` / `_resume()` manage `vcc` and `lna`; `sirf_receive_buf()` doubles as traffic and wake-state detection.

Dependencies/integration: uses GNSS core directly rather than the generic serial helper, because its power sequencing is more specialized. Depends on serdev, GPIO, regulators, runtime PM, and OF compatibles such as `fastrax,uc430`.

Risks/study notes: the no-wakeup GPIO fallback is heuristic and documented as unreliable for long report intervals or power-saving modes. Driver state is split across `gdev_mutex`, `serdev_mutex`, PM state, and IRQ callbacks, so race analysis matters when studying suspend/remove/open interactions.
