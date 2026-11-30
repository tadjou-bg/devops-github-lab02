# DevOps GitHub Lab 02 – Delivery Tracking

## Project Overview

This repository demonstrates practical Git and GitHub workflows through a structured DevOps lab.

The project focuses on version control, collaboration, pull request management, transaction decision documentation, and automated validation using GitHub Actions.

## Features

- Git branching and merging workflows.
- Pull request creation, review, and merging.
- Comparison of merge, squash, and rebase strategies.
- Transaction decision documentation.
- Automated validation using GitHub Actions.
- GitHub Projects for task tracking and delivery management.

## Transaction Decision Guide

The project defines three possible transaction decisions:

- **APPROVE:** The required checks have passed.
- **VERIFY:** The transaction requires manual review.
- **DECLINE:** The transaction has failed a required check.

Detailed explanations are available in [decisions.md](decisions.md).

## Git Workflows

The repository includes documentation covering:

- Merge workflow (`merge.md`)
- Squash workflow (`squash.md`)
- Rebase workflow (`rebase.md`)

## Automated Validation

GitHub Actions is used to automatically validate the transaction decision documentation.

The workflow checks that all three required decision labels are present:

- APPROVE
- VERIFY
- DECLINE

## Project Management

GitHub Projects is used to organize tasks, assign responsibilities, and track project progress.

## Release

**Current version:** v1.0.0

This is the first official release of DevOps GitHub Lab 02.

## Repository Structure

```text
devops-github-lab02/
├── .github/
├── README.md
├── decisions.md
├── merge.md
├── rebase.md
└── squash.md
```

## Author

**GitHub:** [@tadjou-bg](https://github.com/tadjou-bg)
