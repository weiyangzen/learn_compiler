# Research: sources/bpf-next/drivers/vhost/test.c

Source group: `group-003473-a6a6bf6f05f7`
Grouped report: `Docs/researches/groups/group-003473-a6a6bf6f05f7_research.md`

## `sources/bpf-next/drivers/vhost/test.c`
- Purpose: minimal “null”/simulator backend for `/dev/vhost-test`, mainly exercising generic vhost vring, polling, ownership, and feature plumbing without real device I/O.
- Important symbols/config:
  - Single queue device (`VHOST_TEST_VQ_MAX = 1`), only generic `VHOST_FEATURES`.
  - `VHOST_TEST_WEIGHT` and `VHOST_TEST_PKT_WEIGHT` reuse generic fairness logic.
  - `struct vhost_test` is just `vhost_dev` plus one `vhost_virtqueue`.
- Dependencies/integration:
  - Uses the generic core almost exclusively: `vhost_dev_init`, `vhost_get_vq_desc`, `vhost_add_used_and_signal`, `vhost_vring_ioctl`, `vhost_dev_ioctl`, `vhost_dev_flush`.
  - IOCTLs add test-specific controls from `test.h`: `VHOST_TEST_RUN` and `VHOST_TEST_SET_BACKEND`.
- Integration role:
  - `handle_vq()` drains available descriptors, validates simple TX-style layout (out-only), and immediately completes them with zero length.
  - `vhost_test_run()` toggles per-VQ backend state between active (`priv = n`) and inactive, after verifying owner and vring access.
  - `vhost_test_set_backend()` simulates backend bind/unbind and starts/stops kick polling.
- Risks/study notes:
  - `static void *backend;` in `vhost_test_set_backend()` is global across devices, so behavior is intentionally simplistic and not instance-isolated.
  - No payload handling, logging, or data copy means it is best read as a reference for generic control flow, not backend semantics.
  - Error handling mirrors other drivers: ownership checks, access checks, `VHOST_RESET_OWNER`, and flush on ioctl default path.
