# ShardScribe
Reconstruct a short archival excerpt from overlapping, unordered transcriptions. Exact subset search returns a shortest text containing every fragment, the first character offset of each input, and whether another equally short text exists. Ties resolve lexicographically.

## Try it
With Python 3.12 or 3.13, from this directory:
```sh
python3 app.py example.json
python3 -m unittest discover -s tests -v
```
The demo joins dawn, awning and ingot into **dawningot**. Edit the fragments array to try your own case. Offsets are zero-based Unicode character indices. Matching respects spaces and case. The solver accepts up to 12 fragments of 256 characters each because the exact search grows exponentially. Historical accuracy still requires an original source. Typos and missing characters can change the result.

## Verification
Tests include exhaustive permutation comparisons on 40 seeded four-fragment scenarios, ambiguous assemblies, malformed inputs, and a real CLI invocation from another working directory.

---

## Architecture & Repository Map

```mermaid
flowchart TD
    root["ShardScribe"]
    root --> n0["tests/ (2 files): Automated tests"]
    root --> n1["app.py: Application entrypoint"]
    root --> n2["example.json: Structured JSON data / confi"]
    root --> n3["model.py: Python source module"]
    root --> n4["TEST-RESULTS.md: Documentation"]
```

## Project Overview

| Attribute | Details |
| --- | --- |
| **Repository** | `ShardScribe` |
| **Status** | Active repository |
| **Files (tracked scope)** | 8 |
| **Primary Languages** | Python (4) |
| **Tests** | Included |
| **CI / Workflows** | Not configured |
| **License** | Not specified |

## Repository Structure

| Path | Type | Files | Purpose |
| --- | --- | ---: | --- |
| `tests/` | Directory | 2 | Automated test suite |
| `.gitignore` | File | 1 | Git ignore rules |
| `app.py` | File | 1 | Application entrypoint |
| `example.json` | File | 1 | Structured JSON data / config |
| `model.py` | File | 1 | Python source module |
| `README.md` | File | 1 | Project documentation |
| `TEST-RESULTS.md` | File | 1 | Documentation |

## Quick Reference Commands

| Task | Command |
| --- | --- |
| **Run tests** | `pytest` or `python3 -m unittest discover -s tests` |
