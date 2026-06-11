# Research: sources/bpf-next/drivers/macintosh/via-cuda.c

Source group: `group-002069-87c7bab9d8de`
Grouped report: `Docs/researches/groups/group-002069-87c7bab9d8de_research.md`

## `sources/bpf-next/drivers/macintosh/via-cuda.c`
Purpose: low-level Cuda/Egret system-controller driver handling ADB, RTC/time services, and the byte-level VIA handshake protocol.

Important symbols/configuration: VIA register offsets and handshake bits `TREQ`, `TACK`, `TIP`; Egret timing constants; global state machine `enum cuda_state`; request queue `current_req`/`last_req`; ADB driver `via_cuda_driver`; RTC helpers `cuda_get_time()` / `cuda_set_rtc_time()`.

Dependencies: OF or classic Mac VIA discovery, IRQ handling, ADB core, PMAC feature helpers on PPC, RTC conversion helpers.

Integration role: finds and initializes the VIA-attached controller, syncs the bus, enables autopoll, services ADB requests/replies and unsolicited packets, and exposes CUDA time services.

Risks: complex state machine with platform-specific Egret/Cuda polarity and timing differences; queue and reply buffers are small fixed arrays; request IRQ uses handler pointer as `dev_id`; many recovery paths are protocol-timing sensitive.

Study notes: `find_via_cuda()` performs early hardware sync and enables autopoll before `device_initcall(via_cuda_start)` requests IRQs; ADB replies are post-processed to strip CUDA framing and convert “no response” semantics.
