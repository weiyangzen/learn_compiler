# Research: sources/bpf-next/drivers/iio/test/Makefile

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/test/Makefile`
- **Purpose:** Build wiring for IIO KUnit tests.
- **Key symbols/config:** `obj-$(CONFIG_IIO_*_KUNIT_TEST)` lines map config symbols to `iio-test-*.o`; `CFLAGS_iio-test-format.o += $(DISABLE_STRUCTLEAK_PLUGIN)` disables the structleak plugin for one test.
- **Dependencies:** Kbuild config symbols from the companion `Kconfig`.
- **Integration role:** Adds test objects into the kernel build when enabled.
- **Risks / study notes:** Ordering comment again says alphabetical, but the object list is not fully alphabetized. The one-off CFLAGS tweak suggests `iio-test-format.c` interacts with compiler/plugin behavior in a way other tests do not.
