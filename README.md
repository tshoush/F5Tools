# F5Tools

Standalone DNS load-testing toolkit focused on F5 DNS/GTM validation with `dnsperf`.

## Contents

- `dnsperf/README.md` - usage docs
- `dnsperf/run_ramp.sh` - interactive wrapper with defaults/prompts
- `dnsperf/run_ramp.py` - non-interactive ramp runner with CSV/JSON export
- `dnsperf/*.txt` - four 12k unique-query datasets with mixed RR types

## Quick start

```bash
brew install dnsperf
./dnsperf/run_ramp.sh
```

## Notes

- Query files are intentionally unique to reduce cache hit effects.
- `run_ramp.py` auto-detects whether local `dnsperf` supports JSON output.
